# 14.6 TypeScript Patterns and Best Practices

## Industry Patterns

These are the patterns you'll encounter in professional TypeScript codebases. Mastering them is what makes you a TypeScript developer, not just a JavaScript developer who adds types.

> **Video:** [10 TypeScript Tips & Tricks You Should Know](https://www.youtube.com/watch?v=wNsKJMSqtAk) — Matt Pocock

> **Video:** [Advanced TypeScript Patterns — No BS](https://www.youtube.com/watch?v=SQl0k_1KiMg) — Jack Herrington

---

## Pattern 1: Type Branding (Nominal Types)

Prevent mixing up IDs that are all strings:

```typescript
// Without branding — easy to mix up
function getUser(userId: string) { /* ... */ }
function getPost(postId: string) { /* ... */ }
getUser(postId); // No error! But it's wrong.

// With branding — caught at compile time
type UserId = string & { __brand: "UserId" };
type PostId = string & { __brand: "PostId" };

function createUserId(id: string): UserId {
  return id as UserId;
}

function getUser(userId: UserId) { /* ... */ }
function getPost(postId: PostId) { /* ... */ }

const userId = createUserId("user-123");
const postId = "post-456" as PostId;

getUser(userId); // ✓
getUser(postId); // ✗ Error! PostId is not assignable to UserId
```

---

## Pattern 2: Builder Pattern (Fluent API)

```typescript
class QueryBuilder<T> {
  private conditions: string[] = [];
  private _limit?: number;
  private _offset?: number;

  where(condition: string): this {
    this.conditions.push(condition);
    return this;
  }

  limit(n: number): this {
    this._limit = n;
    return this;
  }

  offset(n: number): this {
    this._offset = n;
    return this;
  }

  build(): string {
    let query = `SELECT * FROM table`;
    if (this.conditions.length) query += ` WHERE ${this.conditions.join(" AND ")}`;
    if (this._limit) query += ` LIMIT ${this._limit}`;
    if (this._offset) query += ` OFFSET ${this._offset}`;
    return query;
  }
}

new QueryBuilder()
  .where("active = true")
  .where("role = 'admin'")
  .limit(10)
  .offset(20)
  .build();
```

---

## Pattern 3: Exhaustive Switch (never type)

Ensure all cases are handled:

```typescript
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; side: number }
  | { kind: "rectangle"; width: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.side ** 2;
    case "rectangle":
      return shape.width * shape.height;
    default:
      // If you add a new shape but forget to handle it,
      // TypeScript errors HERE at compile time
      const _exhaustive: never = shape;
      throw new Error(`Unhandled shape: ${_exhaustive}`);
  }
}
```

> **Note:** The `never` type means "this should be unreachable." If you add `{ kind: "triangle" }` to the Shape union but forget a case, TS errors because `triangle` can't be assigned to `never`.

---

## Pattern 4: Result Type (No Exceptions)

Replace try/catch with typed results:

```typescript
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

async function fetchUser(id: string): Promise<Result<User, string>> {
  try {
    const user = await prisma.user.findUnique({ where: { id } });
    if (!user) return { success: false, error: "User not found" };
    return { success: true, data: user };
  } catch {
    return { success: false, error: "Database error" };
  }
}

// Usage — forces you to handle both cases
const result = await fetchUser("123");
if (result.success) {
  console.log(result.data.name); // TS knows data exists
} else {
  console.error(result.error);   // TS knows error exists
}
```

---

## Pattern 5: Type-Safe Environment Variables

```typescript
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"]),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  REDIS_URL: z.string().url().optional(),
});

// Validate at startup — crash early with clear error
const env = envSchema.parse(process.env);

// Type-safe access throughout your app
export default env;
// env.PORT is number (not string!)
// env.DATABASE_URL is string (guaranteed to exist)
// env.REDIS_URL is string | undefined
```

---

## Pattern 6: Mapped Object Types (Config-Driven)

```typescript
const PERMISSIONS = {
  "posts.create": "Create blog posts",
  "posts.delete": "Delete blog posts",
  "users.manage": "Manage user accounts",
  "admin.access": "Access admin panel",
} as const;

type Permission = keyof typeof PERMISSIONS;

interface Role {
  name: string;
  permissions: Permission[];
}

const adminRole: Role = {
  name: "Admin",
  permissions: ["posts.create", "posts.delete", "users.manage", "admin.access"],
};

// TS catches typos in permission strings
const broken: Role = {
  name: "Editor",
  permissions: ["posts.create", "posts.delet"], // ✗ Error: typo caught!
};
```

---

## Best Practices

### 1. Prefer interfaces for objects, type for unions

```typescript
// Interface — extendable, better error messages
interface User {
  id: number;
  name: string;
}

// Type — for unions, intersections, mapped types
type Status = "idle" | "loading" | "error";
type Handler = (event: Event) => void;
```

### 2. Don't use `any` — use `unknown`

```typescript
// ✗ Bad: any disables all type checking
function parse(data: any) {
  return data.name.toUpperCase(); // No error, but crashes if data is null
}

// ✓ Good: unknown forces you to check first
function parse(data: unknown) {
  if (typeof data === "object" && data !== null && "name" in data) {
    return (data as { name: string }).name.toUpperCase();
  }
  throw new Error("Invalid data");
}
```

### 3. Use `satisfies` for type validation without widening

```typescript
type Config = Record<string, { url: string; timeout: number }>;

// satisfies checks the type without changing it
const config = {
  api: { url: "https://jsonplaceholder.typicode.com", timeout: 5000 },
  auth: { url: "https://accounts.google.com", timeout: 3000 },
} satisfies Config;

// config.api.url is still "https://jsonplaceholder.typicode.com" (literal), not string
```

### 4. Use `as const` for configuration objects

```typescript
const HTTP_METHODS = ["GET", "POST", "PUT", "DELETE"] as const;
type HttpMethod = (typeof HTTP_METHODS)[number]; // "GET" | "POST" | "PUT" | "DELETE"
```

### 5. Avoid type assertions (`as`) — use type guards

```typescript
// ✗ Bad: assertion (trust me bro)
const user = data as User;

// ✓ Good: type guard (prove it)
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data && "name" in data;
}

if (isUser(data)) {
  console.log(data.name); // Safely narrowed
}
```

---

## Section 14 Checklist ✅

- [ ] TypeScript project setup with strict config
- [ ] Advanced types: unions, intersections, discriminated unions
- [ ] Utility types: Partial, Pick, Omit, Record, ReturnType
- [ ] Generics: constraints, multiple params, keyof, mapped types
- [ ] React + TypeScript: props, hooks, events, generic components
- [ ] Express + TypeScript: typed routes, middleware, Zod inference
- [ ] Patterns: branding, exhaustive switch, Result type, type guards
- [ ] Best practices: no `any`, use `satisfies`, prefer interfaces

---

**You're now a TypeScript developer.** Go back to the [Home](Home) page to continue your journey.
