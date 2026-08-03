# 8.4 API Testing with Supertest

## What is Supertest?

**Supertest** lets you test Express API endpoints without starting a real server. It sends HTTP requests to your Express app and asserts on the responses.

---

## Setup

```bash
npm install -D supertest
```

Ensure your Express app is exported separately from the server startup:

**src/app.js** (exports the app):
```javascript
import express from "express";
// ... setup middleware, routes ...
export default app;
```

**src/index.js** (starts the server):
```javascript
import app from "./app.js";
app.listen(3000);
```

---

## Basic API Test

**tests/api/posts.test.js:**

```javascript
import { describe, test, expect, beforeAll, afterAll } from "vitest";
import request from "supertest";
import app from "../../src/app.js";

describe("GET /api/posts", () => {
  test("returns 200 and a list of posts", async () => {
    const response = await request(app).get("/api/posts");

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty("data");
    expect(Array.isArray(response.body.data)).toBe(true);
  });

  test("returns pagination metadata", async () => {
    const response = await request(app).get("/api/posts?page=1&limit=5");

    expect(response.body.pagination).toMatchObject({
      page: 1,
      limit: 5,
    });
    expect(response.body.pagination).toHaveProperty("total");
    expect(response.body.pagination).toHaveProperty("totalPages");
  });
});
```

---

## Testing CRUD Operations

```javascript
describe("POST /api/posts", () => {
  let authToken;

  beforeAll(async () => {
    // Login to get a token
    const loginRes = await request(app)
      .post("/api/auth/login")
      .send({ email: "alice@test.com", password: "password123" });
    authToken = loginRes.body.data.token;
  });

  test("creates a post with valid data", async () => {
    const response = await request(app)
      .post("/api/posts")
      .set("Authorization", `Bearer ${authToken}`)
      .send({
        title: "Test Post",
        content: "This is a test post",
        published: true,
      });

    expect(response.status).toBe(201);
    expect(response.body.data).toMatchObject({
      title: "Test Post",
      content: "This is a test post",
      published: true,
    });
    expect(response.body.data).toHaveProperty("id");
    expect(response.body.data).toHaveProperty("createdAt");
  });

  test("returns 401 without auth token", async () => {
    const response = await request(app)
      .post("/api/posts")
      .send({ title: "Test", content: "Content" });

    expect(response.status).toBe(401);
    expect(response.body.error).toHaveProperty("message");
  });

  test("returns 400 with invalid data", async () => {
    const response = await request(app)
      .post("/api/posts")
      .set("Authorization", `Bearer ${authToken}`)
      .send({ title: "" }); // Missing content

    expect(response.status).toBe(400);
    expect(response.body.error.code).toBe("VALIDATION_ERROR");
  });
});

describe("DELETE /api/posts/:id", () => {
  test("deletes own post and returns 204", async () => {
    const response = await request(app)
      .delete("/api/posts/1")
      .set("Authorization", `Bearer ${authToken}`);

    expect(response.status).toBe(204);
  });

  test("returns 403 for another user's post", async () => {
    const response = await request(app)
      .delete("/api/posts/999")
      .set("Authorization", `Bearer ${otherUserToken}`);

    expect(response.status).toBe(403);
  });
});
```

---

## Testing with a Test Database

Use a separate database for tests:

**.env.test:**
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/blog_api_test"
```

**vitest.config.js:**
```javascript
export default defineConfig({
  test: {
    env: { DATABASE_URL: process.env.DATABASE_URL_TEST },
  },
});
```

**tests/setup.js:**
```javascript
import { beforeAll, afterAll } from "vitest";
import prisma from "../src/lib/prisma.js";

beforeAll(async () => {
  // Seed test data
  await prisma.user.create({
    data: {
      email: "alice@test.com",
      name: "Alice",
      password: "$2b$12$hashedpassword", // pre-hashed "password123"
    },
  });
});

afterAll(async () => {
  // Cleanup
  await prisma.comment.deleteMany();
  await prisma.post.deleteMany();
  await prisma.user.deleteMany();
  await prisma.$disconnect();
});
```

---

## Testing Authentication Flows

```javascript
describe("Auth API", () => {
  test("registers a new user", async () => {
    const response = await request(app)
      .post("/api/auth/register")
      .send({
        name: "New User",
        email: "new@test.com",
        password: "securepass123",
      });

    expect(response.status).toBe(201);
    expect(response.body.data).toHaveProperty("token");
    expect(response.body.data.user.email).toBe("new@test.com");
    expect(response.body.data.user).not.toHaveProperty("password"); // Never expose!
  });

  test("rejects duplicate email", async () => {
    const response = await request(app)
      .post("/api/auth/register")
      .send({
        name: "Duplicate",
        email: "alice@test.com", // Already exists
        password: "password123",
      });

    expect(response.status).toBe(409);
  });

  test("login returns token for valid credentials", async () => {
    const response = await request(app)
      .post("/api/auth/login")
      .send({ email: "alice@test.com", password: "password123" });

    expect(response.status).toBe(200);
    expect(response.body.data.token).toBeDefined();
  });

  test("login rejects invalid password", async () => {
    const response = await request(app)
      .post("/api/auth/login")
      .send({ email: "alice@test.com", password: "wrongpass" });

    expect(response.status).toBe(401);
  });
});
```

---

## Summary

- Supertest sends HTTP requests to Express without a running server
- Test status codes, response bodies, and headers
- Test auth flows: register, login, protected routes
- Use a separate test database
- Test both happy paths and error cases (400, 401, 403, 404)

---

**Next:** [8.5 E2E Testing with Playwright →](08-05-E2E-Testing-with-Playwright)
