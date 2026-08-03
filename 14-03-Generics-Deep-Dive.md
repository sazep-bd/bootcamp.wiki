# 14.3 Generics Deep Dive

## Why Generics?

Generics let you write reusable code that works with multiple types while maintaining type safety. Without generics, you'd either lose type information or duplicate code for every type.

> **Video:** [TypeScript Generics Explained — No BS TS](https://www.youtube.com/watch?v=nViEqpgwxHE) — Jack Herrington

> **Video:** [Generics in TypeScript — Full Tutorial](https://www.youtube.com/watch?v=nePDL5lQSE4) — Matt Pocock

---

## Basic Generics

```typescript
// Without generics — loses type info
function first(array: unknown[]): unknown {
  return array[0];
}
const item = first([1, 2, 3]); // unknown — useless!

// With generics — preserves type
function first<T>(array: T[]): T | undefined {
  return array[0];
}
const num = first([1, 2, 3]);       // number
const str = first(["a", "b"]);      // string
const user = first([{ id: 1 }]);    // { id: number }
```

The `<T>` is a type parameter — a placeholder that gets filled in when you call the function.

---

## Generic Constraints

Limit what types are accepted:

```typescript
// T must have a 'length' property
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest("hello", "world!");     // ✓ string has length
longest([1, 2], [1, 2, 3]);    // ✓ array has length
longest(10, 20);                // ✗ Error: number has no length

// T must extend a specific interface
interface HasId {
  id: number;
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

const users = [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }];
const found = findById(users, 1); // { id: number; name: string } | undefined
```

---

## Multiple Type Parameters

```typescript
function map<T, U>(array: T[], transform: (item: T) => U): U[] {
  return array.map(transform);
}

const numbers = map(["1", "2", "3"], s => parseInt(s));
// T = string, U = number → numbers: number[]

// Key-value pair
function createPair<K, V>(key: K, value: V): [K, V] {
  return [key, value];
}

const pair = createPair("name", "Alice"); // [string, string]
const pair2 = createPair(1, true);         // [number, boolean]
```

---

## Generic Interfaces and Types

```typescript
// Generic API response
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

type UserResponse = ApiResponse<User>;
type PostListResponse = ApiResponse<Post[]>;
type PaginatedResponse<T> = ApiResponse<T> & {
  pagination: { page: number; total: number; totalPages: number };
};

// Usage
async function fetchPosts(): Promise<PaginatedResponse<Post[]>> {
  const res = await fetch("/api/posts");
  return res.json();
}
```

---

## Generic Classes

```typescript
class Repository<T extends { id: number }> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  findById(id: number): T | undefined {
    return this.items.find(item => item.id === id);
  }

  findAll(): T[] {
    return [...this.items];
  }

  remove(id: number): boolean {
    const index = this.items.findIndex(item => item.id === id);
    if (index === -1) return false;
    this.items.splice(index, 1);
    return true;
  }
}

interface User { id: number; name: string; email: string }
interface Post { id: number; title: string; content: string }

const userRepo = new Repository<User>();
userRepo.add({ id: 1, name: "Alice", email: "a@b.com" });
const user = userRepo.findById(1); // User | undefined

const postRepo = new Repository<Post>();
postRepo.add({ id: 1, title: "Hello", content: "World" });
```

---

## keyof and Mapped Types

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

// keyof — gets all keys as a union
type UserKeys = keyof User; // "id" | "name" | "email" | "age"

// Generic property accessor (type-safe)
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: "Alice", email: "a@b.com", age: 28 };
const name = getProperty(user, "name");   // string
const age = getProperty(user, "age");     // number
getProperty(user, "invalid");             // ✗ Error!

// Mapped types — transform every property
type Optional<T> = {
  [K in keyof T]?: T[K];
};

type ReadonlyUser = {
  readonly [K in keyof User]: User[K];
};
```

---

## Conditional Types

Types that depend on conditions:

```typescript
// Basic conditional
type IsString<T> = T extends string ? "yes" : "no";
type A = IsString<string>;  // "yes"
type B = IsString<number>;  // "no"

// Extract array element type
type ElementOf<T> = T extends (infer E)[] ? E : never;
type X = ElementOf<string[]>; // string
type Y = ElementOf<number[]>; // number

// Practical: unwrap Promise
type Awaited<T> = T extends Promise<infer U> ? U : T;
type Z = Awaited<Promise<string>>; // string

// Practical: extract function return type
type Return<T> = T extends (...args: any[]) => infer R ? R : never;
```

> **Note:** Conditional types are advanced — you won't write them daily, but you'll read them in library type definitions. Understanding `infer` and `extends` conditions is what separates TypeScript users from TypeScript experts.

---

## Real-World Generic Patterns

### Type-Safe Event Emitter

```typescript
type EventMap = {
  userCreated: { id: number; name: string };
  postPublished: { postId: number; title: string };
  error: { message: string; code: number };
};

class TypedEmitter<T extends Record<string, any>> {
  private listeners: Partial<{ [K in keyof T]: ((data: T[K]) => void)[] }> = {};

  on<K extends keyof T>(event: K, handler: (data: T[K]) => void): void {
    if (!this.listeners[event]) this.listeners[event] = [];
    this.listeners[event]!.push(handler);
  }

  emit<K extends keyof T>(event: K, data: T[K]): void {
    this.listeners[event]?.forEach(handler => handler(data));
  }
}

const emitter = new TypedEmitter<EventMap>();
emitter.on("userCreated", (data) => {
  console.log(data.name); // TS knows this is { id: number; name: string }
});
emitter.emit("userCreated", { id: 1, name: "Alice" }); // ✓
emitter.emit("userCreated", { wrong: true });           // ✗ Error!
```

### Type-Safe API Client

```typescript
type Routes = {
  "GET /users": { response: User[]; params: { page?: number } };
  "GET /users/:id": { response: User; params: { id: string } };
  "POST /users": { response: User; body: CreateUserDto };
  "DELETE /users/:id": { response: void; params: { id: string } };
};

async function api<T extends keyof Routes>(
  route: T,
  options?: Omit<Routes[T], "response">
): Promise<Routes[T]["response"]> {
  // Implementation...
}

const users = await api("GET /users", { params: { page: 1 } }); // User[]
const user = await api("GET /users/:id", { params: { id: "5" } }); // User
```

---

## Practice Exercises

```typescript
// 1. Write a generic function `merge<T, U>(a: T, b: U): T & U`
//    that merges two objects

// 2. Create a generic Stack<T> class with push, pop, and peek methods

// 3. Write a generic function `pluck` that extracts a specific
//    property from an array of objects:
//    pluck([{name: "Alice"}, {name: "Bob"}], "name") → ["Alice", "Bob"]

// 4. Create a type `DeepReadonly<T>` that makes all nested
//    properties readonly (hint: use recursion + conditional types)

// 5. Write a type-safe `createStore` function that infers
//    state shape and action types from the initial config
```

---

## Summary

- Generics = type parameters that get filled in at usage time
- Constraints (`extends`) limit what types are accepted
- `keyof` gets object keys as a union type
- Mapped types transform every property of a type
- Conditional types (`extends ? :`) enable type-level logic
- `infer` extracts types from within other types
- Generics are essential for libraries, utilities, and reusable patterns

---

**Next:** [14.4 TypeScript with React →](14-04-TypeScript-with-React)
