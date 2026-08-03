# 15.4 API Testing with Playwright

## Why API Testing?

API tests are faster than UI tests (no browser needed), more stable, and test the backend directly. A good test strategy has more API tests than E2E tests.

> **Video:** [API Testing with Playwright](https://www.youtube.com/watch?v=z5j6R6vJnEA) — Playwright Official

---

## Playwright's API Request Context

Playwright has built-in API testing — no extra library needed:

```typescript
import { test, expect } from "@playwright/test";

test("GET /users returns list", async ({ request }) => {
  const response = await request.get("https://reqres.in/api/users?page=1");

  expect(response.status()).toBe(200);

  const body = await response.json();
  expect(body.data).toHaveLength(6);
  expect(body.data[0]).toHaveProperty("email");
  expect(body.data[0]).toHaveProperty("first_name");
});
```

---

## Full CRUD Test Suite

```typescript
import { test, expect } from "@playwright/test";

const BASE_URL = "https://reqres.in/api";

test.describe("Users API", () => {
  test("GET /users — list users with pagination", async ({ request }) => {
    const response = await request.get(`${BASE_URL}/users`, {
      params: { page: 2, per_page: 3 },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.page).toBe(2);
    expect(body.per_page).toBe(3);
    expect(body.data.length).toBeLessThanOrEqual(3);
  });

  test("GET /users/:id — single user", async ({ request }) => {
    const response = await request.get(`${BASE_URL}/users/2`);

    expect(response.status()).toBe(200);
    const { data } = await response.json();
    expect(data.id).toBe(2);
    expect(data.email).toBeTruthy();
    expect(data.first_name).toBeTruthy();
  });

  test("GET /users/:id — user not found", async ({ request }) => {
    const response = await request.get(`${BASE_URL}/users/999`);
    expect(response.status()).toBe(404);
  });

  test("POST /users — create user", async ({ request }) => {
    const response = await request.post(`${BASE_URL}/users`, {
      data: { name: "Alice", job: "QA Engineer" },
    });

    expect(response.status()).toBe(201);
    const body = await response.json();
    expect(body.name).toBe("Alice");
    expect(body.job).toBe("QA Engineer");
    expect(body.id).toBeTruthy();
    expect(body.createdAt).toBeTruthy();
  });

  test("PUT /users/:id — update user", async ({ request }) => {
    const response = await request.put(`${BASE_URL}/users/2`, {
      data: { name: "Alice Updated", job: "Senior SDET" },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.name).toBe("Alice Updated");
    expect(body.updatedAt).toBeTruthy();
  });

  test("DELETE /users/:id — delete user", async ({ request }) => {
    const response = await request.delete(`${BASE_URL}/users/2`);
    expect(response.status()).toBe(204);
  });
});
```

---

## Testing Authentication Flows

```typescript
test.describe("Auth API", () => {
  test("POST /login — successful login", async ({ request }) => {
    const response = await request.post(`${BASE_URL}/login`, {
      data: { email: "eve.holt@reqres.in", password: "cityslicka" },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.token).toBeTruthy();
  });

  test("POST /login — missing password returns 400", async ({ request }) => {
    const response = await request.post(`${BASE_URL}/login`, {
      data: { email: "eve.holt@reqres.in" },
    });

    expect(response.status()).toBe(400);
    const body = await response.json();
    expect(body.error).toBe("Missing password");
  });

  test("POST /register — successful registration", async ({ request }) => {
    const response = await request.post(`${BASE_URL}/register`, {
      data: { email: "eve.holt@reqres.in", password: "pistol" },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body.id).toBeTruthy();
    expect(body.token).toBeTruthy();
  });
});
```

---

## Response Schema Validation with Zod

Validate the full response shape (not just status codes):

```bash
npm install zod
```

```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  email: z.string().email(),
  first_name: z.string(),
  last_name: z.string(),
  avatar: z.string().url(),
});

const UsersResponseSchema = z.object({
  page: z.number(),
  data: z.array(UserSchema),
  total: z.number(),
});

test("response matches expected schema", async ({ request }) => {
  const response = await request.get(`${BASE_URL}/users?page=1`);
  const body = await response.json();

  // This throws with clear error if schema doesn't match
  const parsed = UsersResponseSchema.parse(body);
  expect(parsed.data.length).toBeGreaterThan(0);
});
```

---

## Headers and Auth Tokens

```typescript
// Set headers per request
const response = await request.get("/api/profile", {
  headers: {
    Authorization: "Bearer my-token-123",
    "X-Custom-Header": "value",
  },
});

// Or configure globally in playwright.config.ts
use: {
  extraHTTPHeaders: {
    Authorization: "Bearer my-token-123",
  },
},
```

---

## Summary

- Playwright has built-in API testing via `request` fixture
- Test all HTTP methods: GET, POST, PUT, DELETE
- Validate status codes, response bodies, and schemas
- Use Zod for comprehensive schema validation
- Free APIs for practice: reqres.in, jsonplaceholder.typicode.com

---

**Next:** [15.5 BDD with Cucumber + Playwright →](15-05-BDD-Cucumber-Playwright)
