# 12.1 Application Architecture

## Why Architecture Matters

When your app grows beyond a few files, you hit problems:
- Where does this code belong?
- Changing one thing breaks something else
- Hard to test individual pieces
- New developers can't find anything

**Architecture** is how you organize code into layers and boundaries so it stays manageable as it grows.

> **Video:** [Clean Architecture in Node.js](https://www.youtube.com/watch?v=CnailTcJV_U) — Dev Mastery

> **Video:** [Software Architecture — You Need to Know This](https://www.youtube.com/watch?v=f6zXyq4VPP8) — Fireship

---

## The Problem: Spaghetti Code

Without layers, everything depends on everything:

```
❌ Spaghetti Architecture

Route handler:
- Validates input
- Queries database directly
- Applies business rules
- Formats response
- Sends emails
- All in one 200-line function
```

```javascript
// ❌ Everything in the route — unmaintainable
app.post("/api/orders", async (req, res) => {
  // Validation
  if (!req.body.items || req.body.items.length === 0) {
    return res.status(400).json({ error: "Items required" });
  }

  // Database query
  const user = await prisma.user.findUnique({ where: { id: req.user.id } });

  // Business logic
  let total = 0;
  for (const item of req.body.items) {
    const product = await prisma.product.findUnique({ where: { id: item.productId } });
    if (product.stock < item.quantity) {
      return res.status(400).json({ error: `${product.name} out of stock` });
    }
    total += product.price * item.quantity;
  }

  if (user.loyaltyPoints > 1000) {
    total *= 0.9; // 10% discount
  }

  // Database write
  const order = await prisma.order.create({ data: { userId: user.id, total, items: req.body.items } });

  // Update stock
  for (const item of req.body.items) {
    await prisma.product.update({ where: { id: item.productId }, data: { stock: { decrement: item.quantity } } });
  }

  // Send notification
  await sendEmail(user.email, "Order Confirmed", `Order #${order.id} total: $${total}`);

  res.status(201).json({ data: order });
});
```

This is 40+ lines of mixed concerns. It's hard to test, hard to reuse, and changing the email service means editing a route handler.

---

## The Solution: Layered Architecture

Separate code by **responsibility**:

```
┌─────────────────────────────────────────────┐
│           Routes / Controllers               │  ← HTTP concerns (req/res)
├─────────────────────────────────────────────┤
│             Service Layer                    │  ← Business logic
├─────────────────────────────────────────────┤
│           Repository Layer                   │  ← Database access
├─────────────────────────────────────────────┤
│              Database                        │  ← Prisma / SQL
└─────────────────────────────────────────────┘
```

Each layer:
- Only talks to the layer directly below it
- Doesn't know about layers above it
- Has one clear responsibility

> **Note:** This is often called **Clean Architecture**, **Hexagonal Architecture**, or **Onion Architecture** depending on who you ask. The core idea is identical: separate business rules from infrastructure (HTTP, database, email). We keep it practical here — no over-engineering.

---

## Layer 1: Routes (Controller Layer)

**Responsibility:** Handle HTTP — parse requests, call services, format responses.

```typescript
// src/routes/orders.ts
import { Router, Request, Response, NextFunction } from "express";
import { authenticate } from "../middleware/auth.js";
import { validate } from "../middleware/validate.js";
import { createOrderSchema } from "../schemas/orders.js";
import { OrderService } from "../services/order.service.js";

const router = Router();
const orderService = new OrderService();

router.post(
  "/",
  authenticate,
  validate(createOrderSchema),
  async (req: Request, res: Response, next: NextFunction) => {
    try {
      const order = await orderService.createOrder(req.user!.id, req.body);
      res.status(201).json({ data: order });
    } catch (error) {
      next(error);
    }
  }
);

router.get("/:id", authenticate, async (req, res, next) => {
  try {
    const order = await orderService.getOrder(req.params.id, req.user!.id);
    res.json({ data: order });
  } catch (error) {
    next(error);
  }
});

export default router;
```

**Notice:** The route handler is ~5 lines. It doesn't know about the database, email, or discount logic.

---

## Layer 2: Services (Business Logic)

**Responsibility:** Business rules, orchestration, decisions. This is where your app's actual logic lives.

```typescript
// src/services/order.service.ts
import { OrderRepository } from "../repositories/order.repository.js";
import { ProductRepository } from "../repositories/product.repository.js";
import { UserRepository } from "../repositories/user.repository.js";
import { NotificationService } from "./notification.service.js";
import { AppError } from "../utils/errors.js";

export class OrderService {
  private orderRepo = new OrderRepository();
  private productRepo = new ProductRepository();
  private userRepo = new UserRepository();
  private notifications = new NotificationService();

  async createOrder(userId: string, input: CreateOrderInput) {
    // 1. Validate stock availability
    const items = await this.validateAndPriceItems(input.items);

    // 2. Calculate total with discounts
    const user = await this.userRepo.findById(userId);
    const subtotal = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
    const total = this.applyDiscounts(subtotal, user);

    // 3. Create the order
    const order = await this.orderRepo.create({
      userId,
      total,
      items,
    });

    // 4. Update stock
    await this.productRepo.decrementStock(items);

    // 5. Send confirmation (non-blocking)
    this.notifications.sendOrderConfirmation(user.email, order).catch(console.error);

    return order;
  }

  async getOrder(orderId: string, userId: string) {
    const order = await this.orderRepo.findById(orderId);
    if (!order) throw new AppError(404, "NOT_FOUND", "Order not found");
    if (order.userId !== userId) throw new AppError(403, "FORBIDDEN", "Not your order");
    return order;
  }

  private async validateAndPriceItems(items: OrderItemInput[]) {
    const priced = [];
    for (const item of items) {
      const product = await this.productRepo.findById(item.productId);
      if (!product) throw new AppError(404, "NOT_FOUND", `Product ${item.productId} not found`);
      if (product.stock < item.quantity) {
        throw new AppError(400, "OUT_OF_STOCK", `${product.name} has only ${product.stock} left`);
      }
      priced.push({ ...item, price: product.price, name: product.name });
    }
    return priced;
  }

  private applyDiscounts(subtotal: number, user: User): number {
    let total = subtotal;
    if (user.loyaltyPoints > 1000) {
      total *= 0.9; // 10% loyalty discount
    }
    return Math.round(total * 100) / 100;
  }
}
```

**Notice:** The service knows nothing about HTTP (no `req`, `res`). It's pure business logic. You can call it from a route, a CLI command, a background job, or a test — it works the same way.

---

## Layer 3: Repositories (Data Access)

**Responsibility:** Database queries. Abstracts away Prisma/SQL specifics.

```typescript
// src/repositories/order.repository.ts
import prisma from "../lib/prisma.js";

export class OrderRepository {
  async create(data: CreateOrderData) {
    return prisma.order.create({
      data: {
        userId: data.userId,
        total: data.total,
        status: "confirmed",
        items: {
          create: data.items.map(item => ({
            productId: item.productId,
            quantity: item.quantity,
            price: item.price,
          })),
        },
      },
      include: { items: true },
    });
  }

  async findById(id: string) {
    return prisma.order.findUnique({
      where: { id },
      include: { items: { include: { product: true } } },
    });
  }

  async findByUser(userId: string, page: number, limit: number) {
    return prisma.order.findMany({
      where: { userId },
      orderBy: { createdAt: "desc" },
      skip: (page - 1) * limit,
      take: limit,
      include: { items: true },
    });
  }
}
```

```typescript
// src/repositories/product.repository.ts
import prisma from "../lib/prisma.js";

export class ProductRepository {
  async findById(id: string) {
    return prisma.product.findUnique({ where: { id } });
  }

  async decrementStock(items: { productId: string; quantity: number }[]) {
    const updates = items.map(item =>
      prisma.product.update({
        where: { id: item.productId },
        data: { stock: { decrement: item.quantity } },
      })
    );
    await prisma.$transaction(updates);
  }
}
```

**Notice:** If you switch from Prisma to raw SQL or a different database, only this layer changes — services stay untouched.

---

## Full Project Structure

```
src/
├── routes/                  ← Layer 1: HTTP handlers
│   ├── auth.ts
│   ├── orders.ts
│   ├── products.ts
│   └── users.ts
├── services/                ← Layer 2: Business logic
│   ├── order.service.ts
│   ├── auth.service.ts
│   ├── user.service.ts
│   └── notification.service.ts
├── repositories/            ← Layer 3: Data access
│   ├── order.repository.ts
│   ├── product.repository.ts
│   └── user.repository.ts
├── schemas/                 ← Input validation (Zod)
│   ├── auth.ts
│   └── orders.ts
├── middleware/              ← Cross-cutting concerns
│   ├── auth.ts
│   ├── validate.ts
│   └── errorHandler.ts
├── utils/                   ← Shared utilities
│   └── errors.ts
├── lib/                     ← External service clients
│   ├── prisma.ts
│   └── email.ts
├── types/                   ← TypeScript type definitions
│   └── index.ts
├── app.ts                   ← Express app setup
└── index.ts                 ← Entry point (starts server)
```

---

## Why This Works

### 1. Testability

Each layer is independently testable:

```typescript
// Test service without HTTP or database
describe("OrderService", () => {
  test("applies 10% discount for loyal customers", () => {
    const service = new OrderService();
    // Mock the repositories
    const mockUserRepo = { findById: vi.fn().mockResolvedValue({ loyaltyPoints: 1500 }) };
    service["userRepo"] = mockUserRepo as any;

    const total = service["applyDiscounts"](100, { loyaltyPoints: 1500 });
    expect(total).toBe(90);
  });
});
```

### 2. Replaceability

Change your email provider? Only touch `notification.service.ts`.
Switch from PostgreSQL to MongoDB? Only touch the repository layer.
Add a GraphQL API? Add new routes that call the same services.

### 3. Readability

New developer asks "where's the discount logic?" → `services/order.service.ts`.
"Where are the database queries?" → `repositories/`.
"How are HTTP errors handled?" → `middleware/errorHandler.ts`.

---

## Common Mistakes

| Mistake | Why it's bad | Fix |
|---------|-------------|-----|
| Business logic in routes | Can't reuse or test | Move to services |
| Database calls in services directly | Couples to Prisma | Add repository layer |
| Services calling `res.json()` | Couples to HTTP | Return data, let routes format |
| One massive service file | Hard to navigate | Split by domain (orders, users, auth) |
| Over-engineering early | 3 layers for a 5-route app | Start simple, refactor when it hurts |

> **Note:** Don't start with full layered architecture on day one. Start with routes + inline logic. When a route handler grows past ~20 lines or you need to reuse logic, extract a service. When multiple services share the same database queries, extract a repository. Let complexity drive the architecture, not the other way around.

---

## When to Add Each Layer

| App Size | Architecture |
|----------|-------------|
| Prototype / hackathon | Routes only (logic inline) |
| Small app (5-10 routes) | Routes + Services |
| Medium app (10-30 routes) | Routes + Services + Repositories |
| Large app / team project | Full layered + modules per domain |

---

## Beyond Layers: Domain-Driven Design (Preview)

For very large apps, group by **domain** (feature) instead of by layer:

```
src/
├── modules/
│   ├── orders/
│   │   ├── orders.routes.ts
│   │   ├── orders.service.ts
│   │   ├── orders.repository.ts
│   │   ├── orders.schema.ts
│   │   └── orders.types.ts
│   ├── products/
│   │   ├── products.routes.ts
│   │   ├── products.service.ts
│   │   └── ...
│   └── users/
│       └── ...
├── shared/
│   ├── middleware/
│   ├── utils/
│   └── lib/
```

Each module is self-contained. This scales to teams where different people own different domains.

> **Video:** [Domain-Driven Design in 10 Minutes](https://www.youtube.com/watch?v=pMuiVlnGqjk) — IBM Technology

---

## Practice Exercise

Refactor the Blog API from Section 5:

1. Create `src/services/post.service.ts` — move all business logic from routes
2. Create `src/repositories/post.repository.ts` — move all Prisma queries
3. Keep routes thin — just parse input, call service, return response
4. Verify all existing functionality still works
5. Add a test for `PostService.createPost()` that mocks the repository

---

## Summary

- Layered architecture separates concerns: routes → services → repositories
- Routes handle HTTP, services handle business logic, repositories handle data
- Each layer only calls the one below it
- Benefits: testable, replaceable, readable, scalable
- Start simple — add layers when complexity demands it
- For large apps, consider grouping by domain (DDD)

---

**Next:** [13.2 Semantic Versioning →](12-02-Semantic-Versioning)
