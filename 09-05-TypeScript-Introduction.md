# 9.5 TypeScript Introduction

## What is TypeScript?

**TypeScript** is JavaScript with types. It catches errors at development time (before your code runs), making large codebases more maintainable.

> **Video:** [TypeScript Tutorial for Beginners](https://www.youtube.com/watch?v=d56mG7DezGs) — Programming with Mosh

> **Video:** [TypeScript in 100 Seconds](https://www.youtube.com/watch?v=zQnBQ4tB3ZA) — Fireship

> **Note:** TypeScript is now the industry standard for professional JavaScript projects. Over 80% of JS developers use it. It compiles to regular JavaScript — browsers and Node.js never see TypeScript directly. The type annotations are stripped away at build time, leaving clean JS. Think of it as a safety net that disappears in production.

```typescript
// JavaScript — error only at runtime
function add(a, b) { return a + b; }
add("5", 3); // "53" — oops, string concatenation!

// TypeScript — error caught immediately
function add(a: number, b: number): number { return a + b; }
add("5", 3); // ✗ Error: Argument of type 'string' is not assignable
```

---

## Setup

```bash
npm install -D typescript @types/node
npx tsc --init
```

For React projects:
```bash
npm install -D @types/react @types/react-dom
```

**tsconfig.json** (key options):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "jsx": "react-jsx",
    "outDir": "./dist",
    "rootDir": "./src",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Basic Types

```typescript
// Primitives
const name: string = "Alice";
const age: number = 28;
const isActive: boolean = true;

// Arrays
const numbers: number[] = [1, 2, 3];
const names: string[] = ["Alice", "Bob"];

// Object type
const user: { name: string; age: number; email?: string } = {
  name: "Alice",
  age: 28,
};
// ? means optional
```

---

## Interfaces and Types

```typescript
// Interface (for objects — extendable)
interface User {
  id: number;
  name: string;
  email: string;
  role: "admin" | "user"; // Union type (literal)
  createdAt: Date;
}

// Type alias
type PostStatus = "draft" | "published" | "archived";

interface Post {
  id: number;
  title: string;
  content: string;
  status: PostStatus;
  author: User;
  tags: string[];
}
```

---

## Functions

```typescript
// Parameter types + return type
function greet(name: string): string {
  return `Hello, ${name}!`;
}

// Arrow function
const add = (a: number, b: number): number => a + b;

// Optional and default parameters
function createUser(name: string, role: string = "user", bio?: string): User {
  // ...
}

// Function type
type Handler = (req: Request, res: Response) => void;
```

---

## Generics

Write reusable code that works with multiple types:

```typescript
// Generic function
function first<T>(array: T[]): T | undefined {
  return array[0];
}

first<number>([1, 2, 3]);     // number
first<string>(["a", "b"]);    // string

// Generic interface
interface ApiResponse<T> {
  data: T;
  pagination?: { page: number; total: number };
}

type PostsResponse = ApiResponse<Post[]>;
type UserResponse = ApiResponse<User>;
```

---

## TypeScript with React

```tsx
// Props interface
interface ButtonProps {
  label: string;
  variant?: "primary" | "secondary" | "danger";
  disabled?: boolean;
  onClick: () => void;
}

function Button({ label, variant = "primary", disabled, onClick }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled} className={`btn-${variant}`}>
      {label}
    </button>
  );
}

// State typing
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);

// Event typing
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setEmail(e.target.value);
};
```

---

## Summary

- TypeScript adds types to JavaScript, catching errors early
- Use `interface` for object shapes, union types for limited values
- Generics enable reusable typed code
- TypeScript is the industry standard for professional projects
- Start with `strict: true` in tsconfig

---

## Section 9 Checklist ✅

- [ ] ESLint configured and catching errors
- [ ] Prettier formatting on save
- [ ] Husky + lint-staged for pre-commit hooks
- [ ] Conventional commit messages enforced
- [ ] TypeScript basics understood

> **Ready for more?** [Section 14: Advanced TypeScript](13-01-TypeScript-Project-Setup) takes you from basics to professional-level TypeScript — advanced types, generics, React patterns, and industry best practices.

---

**Next:** [10.1 GitHub Actions Basics →](10-01-GitHub-Actions-Basics)
