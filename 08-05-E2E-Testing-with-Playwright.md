# 8.5 E2E Testing with Playwright

## What is E2E Testing?

End-to-end (E2E) tests simulate a real user interacting with your application in a browser. They test the entire stack — frontend, backend, database — together.

---

## What is Playwright?

**Playwright** is a browser automation framework by Microsoft. It supports Chromium, Firefox, and WebKit and is faster and more reliable than older tools like Selenium.

> **Video:** [Playwright Tutorial for Beginners](https://www.youtube.com/watch?v=wawbt1cATsk) — ProgramsBuzz

> **Video:** [Playwright in 100 Seconds](https://www.youtube.com/watch?v=wGr5rz8WGCE) — Fireship

> **Note:** E2E tests are the most valuable for confidence but the slowest to run. The rule of thumb: have many unit tests (fast, cheap), fewer integration tests, and a focused set of E2E tests covering critical user journeys (login, purchase, signup). Don't E2E test every edge case — that's what unit tests are for.

---

## Setup

```bash
npm init playwright@latest
```

When prompted:
- TypeScript or JavaScript: **JavaScript**
- Tests directory: **tests/e2e**
- Add GitHub Actions workflow: **Yes**
- Install browsers: **Yes**

This creates:

```
tests/e2e/
├── example.spec.js
playwright.config.js
```

---

## Configuration

**playwright.config.js:**

```javascript
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests/e2e",
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
  },
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## Your First E2E Test

**tests/e2e/homepage.spec.js:**

```javascript
import { test, expect } from "@playwright/test";

test("homepage has correct title", async ({ page }) => {
  await page.goto("/");
  await expect(page).toHaveTitle(/My App/);
});

test("navigation links work", async ({ page }) => {
  await page.goto("/");

  await page.click('a[href="/posts"]');
  await expect(page).toHaveURL("/posts");
  await expect(page.locator("h1")).toContainText("Posts");
});
```

Run tests:
```bash
npx playwright test
npx playwright test --headed    # See the browser
npx playwright show-report      # View HTML report
```

---

## Common Actions

```javascript
test("user interactions", async ({ page }) => {
  await page.goto("/login");

  // Type into inputs
  await page.fill('input[name="email"]', "alice@example.com");
  await page.fill('input[name="password"]', "password123");

  // Click buttons
  await page.click('button[type="submit"]');

  // Wait for navigation
  await page.waitForURL("/dashboard");

  // Check text is visible
  await expect(page.locator("text=Welcome, Alice")).toBeVisible();

  // Check element exists
  await expect(page.locator(".dashboard-content")).toBeVisible();
});
```

---

## Locator Strategies

```javascript
// By role (preferred — accessible)
page.getByRole("button", { name: "Submit" });
page.getByRole("heading", { name: "Posts" });
page.getByRole("link", { name: "Login" });

// By label
page.getByLabel("Email");
page.getByLabel("Password");

// By placeholder
page.getByPlaceholder("Search...");

// By text
page.getByText("Welcome back!");

// By test ID
page.getByTestId("submit-btn");

// CSS selectors (when no better option)
page.locator(".post-card");
page.locator("#main-content");
```

---

## Testing User Flows

**tests/e2e/auth.spec.js:**

```javascript
import { test, expect } from "@playwright/test";

test.describe("Authentication", () => {
  test("user can register", async ({ page }) => {
    await page.goto("/register");

    await page.getByLabel("Name").fill("New User");
    await page.getByLabel("Email").fill("new@test.com");
    await page.getByLabel("Password").fill("password123");
    await page.getByRole("button", { name: "Register" }).click();

    await page.waitForURL("/");
    await expect(page.getByText("Welcome, New User")).toBeVisible();
  });

  test("user can login and logout", async ({ page }) => {
    await page.goto("/login");

    await page.getByLabel("Email").fill("alice@test.com");
    await page.getByLabel("Password").fill("password123");
    await page.getByRole("button", { name: "Login" }).click();

    await page.waitForURL("/");
    await expect(page.getByText("Welcome, Alice")).toBeVisible();

    // Logout
    await page.getByRole("button", { name: "Logout" }).click();
    await expect(page.getByRole("link", { name: "Login" })).toBeVisible();
  });

  test("shows error for invalid credentials", async ({ page }) => {
    await page.goto("/login");

    await page.getByLabel("Email").fill("alice@test.com");
    await page.getByLabel("Password").fill("wrongpassword");
    await page.getByRole("button", { name: "Login" }).click();

    await expect(page.getByText("Invalid email or password")).toBeVisible();
    await expect(page).toHaveURL("/login"); // Stays on login page
  });
});
```

**tests/e2e/posts.spec.js:**

```javascript
import { test, expect } from "@playwright/test";

test.describe("Blog Posts", () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto("/login");
    await page.getByLabel("Email").fill("alice@test.com");
    await page.getByLabel("Password").fill("password123");
    await page.getByRole("button", { name: "Login" }).click();
    await page.waitForURL("/");
  });

  test("can create a new post", async ({ page }) => {
    await page.goto("/posts/new");

    await page.getByLabel("Title").fill("E2E Test Post");
    await page.getByLabel("Content").fill("Written by Playwright!");
    await page.getByRole("button", { name: "Publish" }).click();

    await page.waitForURL("/posts");
    await expect(page.getByText("E2E Test Post")).toBeVisible();
  });

  test("can view post details", async ({ page }) => {
    await page.goto("/posts");
    await page.getByText("E2E Test Post").click();

    await expect(page.getByRole("heading", { name: "E2E Test Post" })).toBeVisible();
    await expect(page.getByText("Written by Playwright!")).toBeVisible();
  });
});
```

---

## Page Object Pattern

Organize test code into reusable page objects:

**tests/e2e/pages/LoginPage.js:**

```javascript
export class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.getByLabel("Email");
    this.passwordInput = page.getByLabel("Password");
    this.submitButton = page.getByRole("button", { name: "Login" });
    this.errorMessage = page.locator(".error");
  }

  async goto() {
    await this.page.goto("/login");
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

**Usage:**

```javascript
import { LoginPage } from "./pages/LoginPage.js";

test("login works", async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login("alice@test.com", "password123");
  await expect(page).toHaveURL("/");
});
```

---

## Summary

- Playwright automates real browsers for E2E testing
- Tests verify complete user workflows (login, CRUD, navigation)
- Use `getByRole`, `getByLabel`, `getByText` for accessible locators
- Page Objects organize reusable test helpers
- Run with `npx playwright test`; use `--headed` to watch

---

**Next:** [8.6 BDD with Cucumber →](08-06-BDD-with-Cucumber)
