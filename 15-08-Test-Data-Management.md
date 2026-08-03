# 15.8 Test Data Management

## Why It Matters

Tests need data — users, products, orders. Bad test data management leads to flaky tests, test dependencies, and mysterious failures.

> **Video:** [Test Data Management Strategies](https://www.youtube.com/watch?v=1LxRxfHZaXM) — Test Automation University

---

## Principles

1. **Tests create their own data** — never depend on pre-existing data
2. **Tests clean up after themselves** — leave the system as you found it
3. **Tests don't depend on each other** — each test runs independently
4. **Use factories** — generate data programmatically

---

## Faker.js (Generate Realistic Data)

```bash
npm install -D @faker-js/faker
```

```typescript
import { faker } from "@faker-js/faker";

function createUser() {
  return {
    name: faker.person.fullName(),
    email: faker.internet.email(),
    password: faker.internet.password({ length: 12 }),
    phone: faker.phone.number(),
    address: {
      street: faker.location.streetAddress(),
      city: faker.location.city(),
      country: faker.location.country(),
    },
  };
}

function createProduct() {
  return {
    name: faker.commerce.productName(),
    price: parseFloat(faker.commerce.price({ min: 10, max: 500 })),
    description: faker.commerce.productDescription(),
    category: faker.commerce.department(),
    sku: faker.string.alphanumeric(8).toUpperCase(),
  };
}

// Usage in tests
const testUser = createUser();
const testProduct = createProduct();
```

---

## Fixtures (Static Test Data)

For data that needs to be predictable:

**fixtures/users.ts:**

```typescript
export const validUser = {
  email: "testuser@automation.test",
  password: "SecurePass123!",
  name: "Test User",
};

export const adminUser = {
  email: "admin@automation.test",
  password: "AdminPass456!",
  name: "Admin User",
};

export const invalidCredentials = {
  email: "wrong@test.com",
  password: "badpassword",
};
```

---

## API-Based Setup and Teardown

Create data via API before tests, clean up after:

```typescript
import { test, expect } from "@playwright/test";
import { validUser } from "../fixtures/users";

let userId: string;

test.beforeAll(async ({ request }) => {
  // Create test user via API
  const response = await request.post("https://reqres.in/api/users", {
    data: { name: validUser.name, job: "Tester" },
  });
  const body = await response.json();
  userId = body.id;
});

test.afterAll(async ({ request }) => {
  // Clean up — delete test user
  if (userId) {
    await request.delete(`https://reqres.in/api/users/${userId}`);
  }
});

test("user appears in list", async ({ page }) => {
  // Test uses the user created in beforeAll
});
```

---

## Database Seeding (for apps you control)

When testing your own app, seed the database directly:

**fixtures/seed.ts:**

```typescript
import { PrismaClient } from "@prisma/client";
import { faker } from "@faker-js/faker";

const prisma = new PrismaClient();

export async function seedTestData() {
  // Clear existing test data
  await prisma.post.deleteMany({ where: { author: { email: { contains: "@test.com" } } } });
  await prisma.user.deleteMany({ where: { email: { contains: "@test.com" } } });

  // Create test users
  const user = await prisma.user.create({
    data: {
      email: "automation@test.com",
      name: "Automation User",
      password: "$2b$12$hashedpassword",
      posts: {
        create: Array.from({ length: 5 }, () => ({
          title: faker.lorem.sentence(),
          content: faker.lorem.paragraphs(2),
          published: true,
        })),
      },
    },
  });

  return { user };
}

export async function cleanupTestData() {
  await prisma.post.deleteMany({ where: { author: { email: { contains: "@test.com" } } } });
  await prisma.user.deleteMany({ where: { email: { contains: "@test.com" } } });
  await prisma.$disconnect();
}
```

---

## Environment-Specific Data

```
tests/
├── fixtures/
│   ├── users.ts          (user data factories)
│   ├── products.ts       (product data)
│   └── environments.ts   (URLs per environment)
```

**fixtures/environments.ts:**

```typescript
const environments = {
  local: { baseURL: "http://localhost:3000", apiURL: "http://localhost:3000/api" },
  staging: { baseURL: "https://staging.myapp.com", apiURL: "https://staging.myapp.com/api" },
  production: { baseURL: "https://myapp.com", apiURL: "https://myapp.com/api" },
};

export const env = environments[process.env.TEST_ENV || "local"];
```

---

## Summary

- Tests should create and clean up their own data
- Use `@faker-js/faker` for realistic random data
- Use fixtures for predictable, reusable test data
- API calls in `beforeAll`/`afterAll` for setup/teardown
- Database seeding for apps you control
- Environment configs switch between local/staging/prod

---

**Next:** [15.9 CI/CD for Test Automation →](15-09-CICD-for-Test-Automation)
