# 8.2 Unit Testing with Vitest

## What is Vitest?

**Vitest** is a fast unit testing framework built for Vite projects. It's compatible with the Jest API (most popular testing framework) but much faster.

---

## Setup

```bash
npm install -D vitest
```

Add scripts to `package.json`:

```json
"scripts": {
  "test": "vitest run",
  "test:watch": "vitest",
  "test:coverage": "vitest run --coverage"
}
```

Create config (optional — Vitest works with zero config):

**vitest.config.js:**

```javascript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    globals: true, // Use describe/test/expect without importing
  },
});
```

---

## Your First Test

**src/utils/math.js:**

```javascript
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;
export const divide = (a, b) => {
  if (b === 0) throw new Error("Cannot divide by zero");
  return a / b;
};
```

**src/utils/math.test.js:**

```javascript
import { describe, test, expect } from "vitest";
import { add, subtract, multiply, divide } from "./math.js";

describe("Math utilities", () => {
  describe("add", () => {
    test("adds two positive numbers", () => {
      expect(add(2, 3)).toBe(5);
    });

    test("adds negative numbers", () => {
      expect(add(-1, -2)).toBe(-3);
    });

    test("adds zero", () => {
      expect(add(5, 0)).toBe(5);
    });
  });

  describe("divide", () => {
    test("divides two numbers", () => {
      expect(divide(10, 2)).toBe(5);
    });

    test("throws error when dividing by zero", () => {
      expect(() => divide(10, 0)).toThrow("Cannot divide by zero");
    });
  });
});
```

Run: `npm test`

---

## Common Assertions

```javascript
// Equality
expect(value).toBe(5);              // Strict equality (===)
expect(obj).toEqual({ a: 1 });      // Deep equality (objects/arrays)

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();

// Numbers
expect(value).toBeGreaterThan(3);
expect(value).toBeLessThanOrEqual(10);
expect(0.1 + 0.2).toBeCloseTo(0.3); // Floating point

// Strings
expect(str).toContain("hello");
expect(str).toMatch(/pattern/);

// Arrays
expect(arr).toContain("item");
expect(arr).toHaveLength(3);

// Objects
expect(obj).toHaveProperty("name");
expect(obj).toMatchObject({ name: "Alice" }); // Partial match

// Errors
expect(() => fn()).toThrow();
expect(() => fn()).toThrow("specific message");

// Async
await expect(asyncFn()).resolves.toBe("value");
await expect(asyncFn()).rejects.toThrow("error");
```

---

## Mocking

Replace real implementations with test doubles:

### Mock Functions (vi.fn)

```javascript
import { vi, test, expect } from "vitest";

test("tracks calls and arguments", () => {
  const mockFn = vi.fn();

  mockFn("hello");
  mockFn("world");

  expect(mockFn).toHaveBeenCalledTimes(2);
  expect(mockFn).toHaveBeenCalledWith("hello");
  expect(mockFn).toHaveBeenLastCalledWith("world");
  expect(mockFn.mock.calls).toEqual([["hello"], ["world"]]);
});

test("mock return values", () => {
  const mockFn = vi.fn();

  // Return specific values
  mockFn.mockReturnValue("default");
  expect(mockFn()).toBe("default");

  // Return different values in sequence
  mockFn.mockReturnValueOnce("first").mockReturnValueOnce("second");
  expect(mockFn()).toBe("first");
  expect(mockFn()).toBe("second");
  expect(mockFn()).toBe("default"); // Falls back to mockReturnValue

  // Mock resolved value (async)
  mockFn.mockResolvedValue({ id: 1, name: "Alice" });
  const result = await mockFn();
  expect(result).toEqual({ id: 1, name: "Alice" });

  // Mock rejected value (async error)
  mockFn.mockRejectedValue(new Error("Network error"));
  await expect(mockFn()).rejects.toThrow("Network error");
});

test("custom implementation", () => {
  const mockFn = vi.fn((x) => x * 2);

  expect(mockFn(5)).toBe(10);
  expect(mockFn).toHaveBeenCalledWith(5);

  // Change implementation for one call
  mockFn.mockImplementationOnce((x) => x * 10);
  expect(mockFn(5)).toBe(50);
  expect(mockFn(5)).toBe(10); // Back to original
});
```

### Mocking Modules (vi.mock)

```javascript
import { vi, test, expect } from "vitest";
import { sendEmail } from "./email.js";
import { createUser } from "./users.js";

// Mock the entire module — all exports become vi.fn()
vi.mock("./email.js", () => ({
  sendEmail: vi.fn(),
}));

test("sends welcome email after user creation", async () => {
  await createUser({ name: "Alice", email: "alice@test.com" });

  expect(sendEmail).toHaveBeenCalledWith(
    "alice@test.com",
    "Welcome!",
    expect.stringContaining("Alice")
  );
});
```

### Mocking Axios (HTTP Client)

One of the most common mocking needs:

```javascript
import { vi, test, expect, beforeEach } from "vitest";
import axios from "axios";
import { getUsers, createUser } from "./api.js";

// Mock the entire axios module
vi.mock("axios");

beforeEach(() => {
  vi.clearAllMocks(); // Reset call counts between tests
});

test("getUsers fetches from API", async () => {
  // Tell the mock what to return
  axios.get.mockResolvedValue({
    data: { data: [{ id: 1, name: "Alice" }] },
  });

  const users = await getUsers();

  expect(axios.get).toHaveBeenCalledWith("/api/users");
  expect(users).toEqual([{ id: 1, name: "Alice" }]);
});

test("getUsers handles API error", async () => {
  axios.get.mockRejectedValue(new Error("Network error"));

  await expect(getUsers()).rejects.toThrow("Network error");
});

test("createUser posts to API", async () => {
  axios.post.mockResolvedValue({
    data: { id: 1, name: "Alice", email: "alice@test.com" },
  });

  const user = await createUser({ name: "Alice", email: "alice@test.com" });

  expect(axios.post).toHaveBeenCalledWith("/api/users", {
    name: "Alice",
    email: "alice@test.com",
  });
  expect(user.id).toBe(1);
});
```

### Mocking fetch (Built-In)

```javascript
import { vi, test, expect, beforeEach } from "vitest";
import { fetchPosts } from "./posts.js";

// Mock global fetch
beforeEach(() => {
  global.fetch = vi.fn();
});

test("fetchPosts returns data", async () => {
  fetch.mockResolvedValue({
    ok: true,
    json: async () => ({ data: [{ id: 1, title: "Post 1" }] }),
  });

  const posts = await fetchPosts();

  expect(fetch).toHaveBeenCalledWith("https://jsonplaceholder.typicode.com/posts");
  expect(posts).toEqual([{ id: 1, title: "Post 1" }]);
});

test("fetchPosts throws on HTTP error", async () => {
  fetch.mockResolvedValue({
    ok: false,
    status: 500,
    statusText: "Internal Server Error",
  });

  await expect(fetchPosts()).rejects.toThrow();
});
```

### Mocking Database (Prisma)

```javascript
import { vi, test, expect, beforeEach } from "vitest";
import prisma from "../lib/prisma.js";
import { getPostById, createPost } from "./post.service.js";

// Mock the Prisma client
vi.mock("../lib/prisma.js", () => ({
  default: {
    post: {
      findUnique: vi.fn(),
      findMany: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn(),
    },
    user: {
      findUnique: vi.fn(),
    },
  },
}));

beforeEach(() => {
  vi.clearAllMocks();
});

test("getPostById returns the post", async () => {
  const mockPost = { id: 1, title: "Test", content: "Hello", authorId: 1 };
  prisma.post.findUnique.mockResolvedValue(mockPost);

  const post = await getPostById(1);

  expect(prisma.post.findUnique).toHaveBeenCalledWith({
    where: { id: 1 },
    include: expect.any(Object),
  });
  expect(post).toEqual(mockPost);
});

test("getPostById returns null for non-existent", async () => {
  prisma.post.findUnique.mockResolvedValue(null);

  const post = await getPostById(999);
  expect(post).toBeNull();
});

test("createPost saves to database", async () => {
  const input = { title: "New Post", content: "Body", authorId: 1 };
  const mockCreated = { id: 5, ...input, createdAt: new Date() };
  prisma.post.create.mockResolvedValue(mockCreated);

  const result = await createPost(input);

  expect(prisma.post.create).toHaveBeenCalledWith({
    data: input,
  });
  expect(result.id).toBe(5);
});
```

### Mocking Environment Variables

```javascript
import { vi, test, expect, beforeEach, afterEach } from "vitest";

beforeEach(() => {
  vi.stubEnv("API_KEY", "test-key-123");
  vi.stubEnv("NODE_ENV", "test");
});

afterEach(() => {
  vi.unstubAllEnvs();
});

test("uses the mocked API key", () => {
  expect(process.env.API_KEY).toBe("test-key-123");
  expect(process.env.NODE_ENV).toBe("test");
});
```

### Partial Mocking (Keep Some Real, Mock Some)

```javascript
import { vi, test, expect } from "vitest";

// Only mock specific exports, keep the rest real
vi.mock("./utils.js", async (importOriginal) => {
  const actual = await importOriginal();
  return {
    ...actual,                    // Keep all real implementations
    sendEmail: vi.fn(),           // Override only this one
    generateReport: vi.fn(),     // And this one
  };
});
```

### Spying (Watch Without Replacing)

```javascript
import { vi, test, expect } from "vitest";
import * as mathUtils from "./math.js";

test("spy on a function without changing it", () => {
  const spy = vi.spyOn(mathUtils, "add");

  const result = mathUtils.add(2, 3); // Still runs the REAL function

  expect(result).toBe(5);              // Real result
  expect(spy).toHaveBeenCalledWith(2, 3); // But we can check it was called
  expect(spy).toHaveBeenCalledTimes(1);

  spy.mockRestore(); // Remove the spy
});

// Spy + override (temporarily change behavior)
test("spy and override", () => {
  const spy = vi.spyOn(console, "error").mockImplementation(() => {});

  console.error("This won't actually print");

  expect(spy).toHaveBeenCalledWith("This won't actually print");
  spy.mockRestore();
});
```

### Resetting and Clearing Mocks

```javascript
import { vi, beforeEach, afterEach } from "vitest";

beforeEach(() => {
  vi.clearAllMocks();    // Reset call counts + return values (most common)
});

// Or more granular:
// vi.resetAllMocks()    — clear + remove mockImplementation
// vi.restoreAllMocks()  — clear + restore original implementation (spies)
```

> **Note:** Use `vi.clearAllMocks()` in `beforeEach` to prevent test pollution. Without it, mock call counts leak between tests — causing false passes or mysterious failures.

---

### ESM vs CommonJS Mocking

Vitest handles both, but there's a subtle difference with `vi.spyOn`:

**ES Modules (import/export) — named exports are read-only:**

```javascript
// math.js (ESM)
export const add = (a, b) => a + b;

// ✗ This WON'T work — ESM exports are immutable bindings
import { add } from "./math.js";
vi.spyOn({ add }, "add"); // Spy on a copy, not the actual export!

// ✓ This works — import as namespace object
import * as mathUtils from "./math.js";
vi.spyOn(mathUtils, "add");

// ✓ Or use vi.mock() (always works regardless of module system)
vi.mock("./math.js", () => ({
  add: vi.fn((a, b) => a + b),
}));
```

**CommonJS (require/module.exports) — exports are mutable:**

```javascript
// math.js (CJS)
module.exports = { add: (a, b) => a + b };

// ✓ Works fine — CJS exports are object properties
const math = require("./math.js");
vi.spyOn(math, "add");
```

**Rule of thumb:**
- Use `vi.mock()` for everything — it works identically for ESM and CJS
- Use `vi.spyOn()` with `import * as` namespace imports for ESM
- Use `vi.spyOn()` directly on the object for CJS

> **Note:** Since this bootcamp uses ES Modules throughout (`"type": "module"`), always use either `vi.mock()` or `import * as namespace` + `vi.spyOn(namespace, "fn")`. You'll encounter CJS in older codebases and some npm packages that haven't migrated.

### Mocking Timers

```javascript
import { vi, test, expect, beforeEach, afterEach } from "vitest";

beforeEach(() => vi.useFakeTimers());
afterEach(() => vi.useRealTimers());

test("debounce waits before calling", () => {
  const fn = vi.fn();
  const debounced = debounce(fn, 500);

  debounced();
  expect(fn).not.toHaveBeenCalled();

  vi.advanceTimersByTime(500);
  expect(fn).toHaveBeenCalledTimes(1);
});

test("setInterval runs multiple times", () => {
  const fn = vi.fn();
  setInterval(fn, 1000);

  vi.advanceTimersByTime(3000);
  expect(fn).toHaveBeenCalledTimes(3);
});

test("advance to next timer", () => {
  const fn = vi.fn();
  setTimeout(fn, 5000);

  vi.runAllTimers(); // Fast-forward all pending timers
  expect(fn).toHaveBeenCalled();
});
```

### Mocking Date/Time

```javascript
import { vi, test, expect, beforeEach, afterEach } from "vitest";

beforeEach(() => {
  vi.useFakeTimers();
  vi.setSystemTime(new Date("2025-06-15T10:00:00Z"));
});

afterEach(() => {
  vi.useRealTimers();
});

test("uses the mocked date", () => {
  expect(new Date().toISOString()).toBe("2025-06-15T10:00:00.000Z");
  expect(Date.now()).toBe(1750068000000);
});
``````

---

## Testing Async Code

```javascript
import { describe, test, expect, vi } from "vitest";

// Mock fetch
global.fetch = vi.fn();

describe("fetchUsers", () => {
  test("returns users on success", async () => {
    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => ({ data: [{ id: 1, name: "Alice" }] }),
    });

    const users = await fetchUsers();
    expect(users).toEqual([{ id: 1, name: "Alice" }]);
  });

  test("throws on network error", async () => {
    fetch.mockRejectedValueOnce(new Error("Network error"));

    await expect(fetchUsers()).rejects.toThrow("Network error");
  });
});
```

---

## Setup and Teardown

```javascript
import { describe, test, beforeAll, afterAll, beforeEach, afterEach } from "vitest";

describe("Database tests", () => {
  beforeAll(async () => {
    // Run once before all tests in this describe
    await connectDatabase();
  });

  afterAll(async () => {
    // Run once after all tests
    await disconnectDatabase();
  });

  beforeEach(async () => {
    // Run before each test
    await clearDatabase();
  });

  afterEach(() => {
    // Run after each test
    vi.restoreAllMocks();
  });
});
```

---

## Real-World Example: Testing a Service

**src/services/cart.js:**

```javascript
export function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

export function applyDiscount(total, discountPercent) {
  if (discountPercent < 0 || discountPercent > 100) {
    throw new Error("Invalid discount");
  }
  return total * (1 - discountPercent / 100);
}
```

**src/services/cart.test.js:**

```javascript
import { describe, test, expect } from "vitest";
import { calculateTotal, applyDiscount } from "./cart.js";

describe("Cart Service", () => {
  describe("calculateTotal", () => {
    test("returns 0 for empty array", () => {
      expect(calculateTotal([])).toBe(0);
    });

    test("calculates single item", () => {
      expect(calculateTotal([{ price: 10, quantity: 2 }])).toBe(20);
    });

    test("calculates multiple items", () => {
      const items = [
        { price: 10, quantity: 2 },
        { price: 5, quantity: 3 },
      ];
      expect(calculateTotal(items)).toBe(35);
    });
  });

  describe("applyDiscount", () => {
    test("applies 20% discount", () => {
      expect(applyDiscount(100, 20)).toBe(80);
    });

    test("throws for negative discount", () => {
      expect(() => applyDiscount(100, -5)).toThrow("Invalid discount");
    });

    test("throws for discount over 100", () => {
      expect(() => applyDiscount(100, 150)).toThrow("Invalid discount");
    });
  });
});
```

---

## Summary

- Vitest is fast, Jest-compatible, and works great with Vite
- Use `describe` to group, `test` to define, `expect` to assert
- Mock external dependencies with `vi.mock()` and `vi.fn()`
- Test edge cases: empty inputs, errors, boundaries
- Run `npm test` for single run, `vitest` for watch mode

---

**Next:** [8.3 Component Testing →](08-03-Component-Testing)
