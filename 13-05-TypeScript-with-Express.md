# 13.5 TypeScript with Express

## Why TypeScript for APIs?

Backend code handles money, user data, and business logic. Bugs here are expensive. TypeScript catches entire categories of runtime errors before deployment:
- Wrong property names on database results
- Missing fields in request bodies
- Incorrect response shapes

> **Video:** [TypeScript + Express — Full API Setup](https://www.youtube.com/watch?v=qy8PxD3alWw) — TomDoesTech

---

## Project Setup

```bash
mkdir api-ts && cd api-ts
npm init -y
npm install express cors helmet
npm install -D typescript @types/express @types/cors @types/node tsx
npx tsc --init
```

**tsconfig.json** (key parts):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "noUncheckedIndexedAccess": true
  }
}
```

**package.json:**

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "typecheck": "tsc --noEmit"
  }
}
```

---

## Typed Request and Response

```typescript
import { Request, Response, NextFunction } from "express";

// Define shapes
interface CreatePostBody {
  title: string;
  content: string;
  published?: boolean;
}

interface PostParams {
  id: string;
}

interface PaginationQuery {
  page?: string;
  limit?: string;
  search?: string;
}

// Typed route handlers
app.get("/api/posts", (req: Request<{}, {}, {}, PaginationQuery>, res: Response) => {
  const page = Number(req.query.page) || 1;
  const limit = Number(req.query.limit) || 10;
  // TS knows req.query has page, limit, search
});

app.post("/api/posts", (req: Request<{}, {}, CreatePostBody>, res: Response) => {
  const { title, content, published } = req.body;
  // TS knows exactly what's in the body
});

app.get("/api/posts/:id", (req: Request<PostParams>, res: Response) => {
  const { id } = req.params; // string
});
```

---

## Typed Middleware

```typescript
import { Request, Response, NextFunction } from "express";

// Extend Request to include custom properties
interface AuthenticatedRequest extends Request {
  user: { id: number; email: string; role: string };
}

const authenticate = (req: Request, res: Response, next: NextFunction): void => {
  const token = req.headers.authorization?.split(" ")[1];
  if (!token) {
    res.status(401).json({ error: "Unauthorized" });
    return;
  }

  try {
    const payload = verifyToken(token);
    (req as AuthenticatedRequest).user = payload;
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
};

// Use in route
app.get("/api/profile", authenticate, (req: Request, res: Response) => {
  const user = (req as AuthenticatedRequest).user;
  res.json({ user });
});
```

### Cleaner Approach with Declaration Merging

```typescript
// src/types/express.d.ts
declare global {
  namespace Express {
    interface Request {
      user?: { id: number; email: string; role: string };
    }
  }
}

export {};

// Now req.user is available everywhere after auth middleware
app.get("/api/profile", authenticate, (req, res) => {
  res.json({ user: req.user }); // TS knows about req.user
});
```

---

## Typed Error Handling

```typescript
// Custom error class
class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string
  ) {
    super(message);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, "NOT_FOUND", `${resource} not found`);
  }
}

class ValidationError extends AppError {
  constructor(public details: { field: string; message: string }[]) {
    super(400, "VALIDATION_ERROR", "Validation failed");
  }
}

// Error handler middleware
const errorHandler = (err: Error, req: Request, res: Response, next: NextFunction): void => {
  if (err instanceof AppError) {
    res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message,
        ...(err instanceof ValidationError && { details: err.details }),
      },
    });
    return;
  }

  console.error(err);
  res.status(500).json({ error: { code: "INTERNAL", message: "Something went wrong" } });
};
```

---

## Zod + TypeScript (Infer Types from Schemas)

Instead of defining types AND validation schemas separately, infer types from Zod:

```typescript
import { z } from "zod";

// Define schema once
const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1),
  published: z.boolean().default(false),
  tags: z.array(z.string()).optional(),
});

// Infer the TypeScript type FROM the schema
type CreatePostInput = z.infer<typeof createPostSchema>;
// { title: string; content: string; published: boolean; tags?: string[] }

// Single source of truth — schema validates AND types
const validate = <T>(schema: z.ZodSchema<T>, data: unknown): T => {
  const result = schema.safeParse(data);
  if (!result.success) {
    throw new ValidationError(
      result.error.errors.map(e => ({ field: e.path.join("."), message: e.message }))
    );
  }
  return result.data;
};

app.post("/api/posts", authenticate, (req, res, next) => {
  try {
    const data = validate(createPostSchema, req.body); // typed as CreatePostInput
    // data.title is string, data.tags is string[] | undefined
  } catch (error) {
    next(error);
  }
});
```

> **Note:** This `z.infer` pattern is the industry standard. You never define a type and a schema separately — the schema IS the type definition. If you change the schema, the type updates automatically. One source of truth.

---

## Typed Prisma (Automatic)

Prisma generates types from your schema automatically:

```typescript
import { PrismaClient, Post, User } from "@prisma/client";

const prisma = new PrismaClient();

// Return types are inferred from your schema
async function getPublishedPosts(): Promise<(Post & { author: User })[]> {
  return prisma.post.findMany({
    where: { published: true },
    include: { author: true },
  });
}

// Prisma infers this automatically — you usually don't need explicit types
const posts = await prisma.post.findMany({
  select: { id: true, title: true, author: { select: { name: true } } },
});
// Type: { id: number; title: string; author: { name: string } }[]
```

---

## Summary

- Express types: `Request<Params, ResBody, ReqBody, Query>`
- Extend `Express.Request` for custom properties (auth user)
- Custom error classes with typed properties
- `z.infer<typeof schema>` — single source of truth for types + validation
- Prisma generates types automatically from your schema
- `tsx watch` for instant dev feedback

---

**Next:** [14.6 TypeScript Patterns and Best Practices →](13-06-TypeScript-Patterns)
