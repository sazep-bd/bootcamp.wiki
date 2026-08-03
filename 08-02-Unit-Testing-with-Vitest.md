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

### Mock Functions

```javascript
import { vi, test, expect } from "vitest";

test("calls callback with correct argument", () => {
  const mockFn = vi.fn();

  mockFn("hello");
  mockFn("world");

  expect(mockFn).toHaveBeenCalledTimes(2);
  expect(mockFn).toHaveBeenCalledWith("hello");
  expect(mockFn).toHaveBeenLastCalledWith("world");
});
```

### Mocking Modules

```javascript
import { vi, test, expect } from "vitest";
import { sendEmail } from "./email.js";
import { createUser } from "./users.js";

// Mock the email module
vi.mock("./email.js", () => ({
  sendEmail: vi.fn(),
}));

test("sends welcome email after user creation", async () => {
  await createUser({ name: "Alice", email: "alice@example.com" });

  expect(sendEmail).toHaveBeenCalledWith(
    "alice@example.com",
    "Welcome!",
    expect.stringContaining("Alice")
  );
});
```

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
```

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
