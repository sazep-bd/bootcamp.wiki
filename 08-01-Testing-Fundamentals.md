# 8.1 Testing Fundamentals

## Why Test?

Testing gives you confidence that your code works correctly — now and after future changes. Without tests, every change is a gamble.

> **Video:** [Testing in JavaScript — Complete Course](https://www.youtube.com/watch?v=u6QfIXgjwGQ) — The Net Ninja

> **Video:** [Test Driven Development (TDD) Explained](https://www.youtube.com/watch?v=Jv2uxzhPFl4) — Fireship

**Benefits:**
- Catch bugs before users do
- Refactor with confidence (change code without breaking things)
- Document expected behavior
- Faster development (less manual testing)
- Required for CI/CD pipelines

---

## Types of Tests

### The Testing Pyramid

```
        /\
       /  \        E2E Tests (few, slow, expensive)
      /    \       Simulate real user behavior
     /──────\
    /        \     Integration Tests (some)
   /          \    Multiple units working together
  /────────────\
 /              \  Unit Tests (many, fast, cheap)
/________________\ Test individual functions/components
```

| Type | What it tests | Speed | Tools |
|------|--------------|-------|-------|
| **Unit** | Single functions, components | Very fast | Vitest |
| **Integration** | Multiple units together | Fast | Vitest, Supertest |
| **Component** | React components with user interaction | Fast | React Testing Library |
| **API/Contract** | HTTP endpoints | Medium | Supertest |
| **E2E** | Full user workflows in a browser | Slow | Playwright |
| **BDD** | Business requirements in plain language | Medium | Cucumber |

---

## Test Structure: AAA Pattern

Every test follows **Arrange, Act, Assert**:

```javascript
test("adds two numbers correctly", () => {
  // Arrange — set up the data
  const a = 5;
  const b = 3;

  // Act — perform the action
  const result = add(a, b);

  // Assert — verify the outcome
  expect(result).toBe(8);
});
```

---

## What Makes a Good Test?

1. **Independent** — each test runs in isolation
2. **Deterministic** — same result every time
3. **Fast** — milliseconds, not seconds
4. **Readable** — acts as documentation
5. **Focused** — tests one thing

---

## What to Test

| Test | Don't Test |
|------|-----------|
| Business logic | Third-party libraries |
| Edge cases | Implementation details |
| Error handling | Trivial getters/setters |
| User interactions | CSS styling |
| API contracts | Framework internals |

---

## Test Naming Convention

```javascript
// Pattern: [unit] [scenario] [expected result]
test("calculateTotal returns 0 for an empty cart", () => { });
test("login rejects invalid credentials with 401", () => { });
test("user can submit the registration form", () => { });

// Or using describe blocks
describe("CartService", () => {
  describe("calculateTotal", () => {
    test("returns 0 for empty cart", () => { });
    test("sums item prices correctly", () => { });
    test("applies discount codes", () => { });
  });
});
```

---

## Our Testing Stack

| Tool | Purpose |
|------|---------|
| **Vitest** | Test runner + assertions (unit & integration) |
| **React Testing Library** | Test React components |
| **Supertest** | Test Express API endpoints |
| **Playwright** | End-to-end browser testing |
| **Cucumber** | BDD with Gherkin syntax |

---

## Summary

- Tests prevent regressions and enable confident refactoring
- Unit tests are fast and numerous; E2E tests are slow but comprehensive
- Follow AAA: Arrange, Act, Assert
- Test behavior, not implementation
- Name tests clearly: what, when, then

---

**Next:** [8.2 Unit Testing with Vitest →](08-02-Unit-Testing-with-Vitest)
