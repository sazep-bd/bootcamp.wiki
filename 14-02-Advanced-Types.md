# 14.2 Advanced Types

## Beyond the Basics

This page covers the type system features that separate juniors from seniors.

> **Video:** [Advanced TypeScript Types You Need to Know](https://www.youtube.com/watch?v=dLPgQRbVquo) — Web Dev Simplified

> **Video:** [TypeScript Utility Types — All of Them Explained](https://www.youtube.com/watch?v=EU0wg4FPHoE) — Matt Pocock

---

## Union Types

A value that can be one of several types:

```typescript
type Status = "idle" | "loading" | "success" | "error";
type ID = string | number;

function printId(id: ID) {
  if (typeof id === "string") {
    console.log(id.toUpperCase()); // TS knows it's a string here
  } else {
    console.log(id.toFixed(2));    // TS knows it's a number here
  }
}
```

---

## Intersection Types

Combine multiple types into one:

```typescript
type HasName = { name: string };
type HasEmail = { email: string };
type HasAge = { age: number };

type User = HasName & HasEmail & HasAge;
// User must have ALL three properties

const user: User = { name: "Alice", email: "a@b.com", age: 28 };
```

---

## Discriminated Unions (Tagged Unions)

The most powerful pattern for modeling state:

```typescript
type ApiState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string };

function renderPosts(state: ApiState<Post[]>) {
  switch (state.status) {
    case "idle":
      return <p>Click to load</p>;
    case "loading":
      return <Spinner />;
    case "success":
      return <PostList posts={state.data} />; // TS knows data exists here
    case "error":
      return <Error message={state.error} />; // TS knows error exists here
  }
}
```

> **Note:** Discriminated unions are how professional codebases model async state, form state, API responses, and any "one of these shapes" scenario. The `status` field is the "discriminant" — TypeScript uses it to narrow the type in each branch.

> **Video:** [Discriminated Unions — TypeScript's Best Feature](https://www.youtube.com/watch?v=6GRaFd3bets) — Matt Pocock

---

## Literal Types and const Assertions

```typescript
// Literal type — only this exact value is allowed
let direction: "north" | "south" | "east" | "west";
direction = "north"; // ✓
direction = "up";    // ✗ Error

// const assertion — narrowest possible type
const config = {
  api: "https://jsonplaceholder.typicode.com",
  timeout: 5000,
} as const;
// Type: { readonly api: "https://jsonplaceholder.typicode.com"; readonly timeout: 5000 }
// Without 'as const': { api: string; timeout: number }
```

---

## Type Narrowing

TypeScript narrows types based on runtime checks:

```typescript
function processValue(value: string | number | null) {
  // typeof guard
  if (typeof value === "string") {
    return value.toUpperCase(); // string
  }

  // truthiness guard
  if (!value) {
    return "empty"; // null (narrowed out string and number)
  }

  return value.toFixed(2); // number
}

// instanceof guard
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.log(error.message); // Error
  } else if (typeof error === "string") {
    console.log(error); // string
  } else {
    console.log("Unknown error");
  }
}

// 'in' operator guard
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird) {
  if ("swim" in animal) {
    animal.swim(); // Fish
  } else {
    animal.fly();  // Bird
  }
}
```

---

## Utility Types

TypeScript provides built-in types that transform other types:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// Partial — all properties optional
type UpdateUser = Partial<User>;
// { id?: number; name?: string; email?: string; ... }

// Required — all properties required
type CompleteUser = Required<User>;

// Pick — select specific properties
type PublicUser = Pick<User, "id" | "name" | "email">;
// { id: number; name: string; email: string }

// Omit — exclude specific properties
type UserWithoutPassword = Omit<User, "password">;
// { id: number; name: string; email: string; createdAt: Date }

// Readonly — all properties immutable
type FrozenUser = Readonly<User>;

// Record — define key-value shape
type UserRoles = Record<string, "admin" | "user" | "moderator">;
// { [key: string]: "admin" | "user" | "moderator" }

// ReturnType — extract function return type
function getUser() { return { id: 1, name: "Alice" }; }
type UserReturn = ReturnType<typeof getUser>;
// { id: number; name: string }

// Parameters — extract function parameter types
type GetUserParams = Parameters<typeof getUser>;
// []
```

### Combining Utility Types (common pattern)

```typescript
// Create a DTO from an entity
type CreateUserDto = Omit<User, "id" | "createdAt">;
// { name: string; email: string; password: string }

type UpdateUserDto = Partial<Omit<User, "id" | "createdAt">>;
// { name?: string; email?: string; password?: string }

type PublicUser = Omit<User, "password">;
// { id: number; name: string; email: string; createdAt: Date }
```

---

## Template Literal Types

```typescript
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiPath = `/api/${string}`;
type EventName = `on${Capitalize<string>}`;

// Builds type from combinations
type Endpoint = `${HttpMethod} ${ApiPath}`;
// "GET /api/users" | "POST /api/users" | etc.
```

---

## Indexed Access Types

Extract types from other types:

```typescript
interface ApiResponse {
  data: {
    users: User[];
    pagination: { page: number; total: number };
  };
  status: number;
}

type Users = ApiResponse["data"]["users"];        // User[]
type Pagination = ApiResponse["data"]["pagination"]; // { page: number; total: number }
type Status = ApiResponse["status"];               // number

// From array items
type SingleUser = ApiResponse["data"]["users"][number]; // User
```

---

## Practice Exercises

```typescript
// 1. Create a discriminated union for a form field state:
//    idle | focused | valid | invalid (with error message)

// 2. Create a type PublicPost that is Post without "authorId" and "draft"

// 3. Create a type that makes only "name" and "email" required
//    but all other User fields optional

// 4. Write a function that accepts string | number | boolean
//    and returns a different message for each type (use narrowing)

// 5. Create a Record type mapping HTTP status codes to messages:
//    { 200: "OK", 404: "Not Found", 500: "Server Error" }
```

---

## Summary

- Union types (`A | B`) for values that could be multiple types
- Discriminated unions for modeling complex state (THE most important pattern)
- Type narrowing lets TS infer types from runtime checks
- Utility types (`Partial`, `Pick`, `Omit`, `Record`) transform types
- `as const` creates the narrowest possible type
- Template literal types build string types from patterns

---

**Next:** [14.3 Generics Deep Dive →](14-03-Generics-Deep-Dive)
