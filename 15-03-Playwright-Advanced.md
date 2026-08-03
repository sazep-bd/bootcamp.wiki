# 15.3 Playwright Advanced

## Page Object Model (POM)

The most important pattern for maintainable test code. Encapsulate page interactions in classes:

> **Video:** [Page Object Model with Playwright](https://www.youtube.com/watch?v=1TAvTjLSC9c) — Playwright Official

---

## Why Page Objects?

Without POM, selectors are scattered across tests. If the UI changes, you fix 50 files.

With POM, selectors live in one place per page. UI change? Fix one file.

```
❌ Without POM: selectors duplicated everywhere
✓ With POM: one class per page, tests read like English
```

---

## Creating Page Objects

**pages/LoginPage.ts:**

```typescript
import { Page, Locator, expect } from "@playwright/test";

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel("Email");
    this.passwordInput = page.getByLabel("Password");
    this.submitButton = page.getByRole("button", { name: "Sign in" });
    this.errorMessage = page.getByRole("alert");
  }

  async goto() {
    await this.page.goto("/login");
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectError(message: string) {
    await expect(this.errorMessage).toContainText(message);
  }

  async expectLoggedIn() {
    await expect(this.page).toHaveURL(/.*dashboard/);
  }
}
```

**pages/DashboardPage.ts:**

```typescript
import { Page, Locator, expect } from "@playwright/test";

export class DashboardPage {
  readonly page: Page;
  readonly welcomeMessage: Locator;
  readonly logoutButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.welcomeMessage = page.getByRole("heading", { level: 1 });
    this.logoutButton = page.getByRole("button", { name: "Logout" });
  }

  async expectWelcome(name: string) {
    await expect(this.welcomeMessage).toContainText(name);
  }

  async logout() {
    await this.logoutButton.click();
    await expect(this.page).toHaveURL(/.*login/);
  }
}
```

---

## Using Page Objects in Tests

```typescript
import { test } from "@playwright/test";
import { LoginPage } from "../pages/LoginPage";
import { DashboardPage } from "../pages/DashboardPage";

test.describe("Authentication", () => {
  test("successful login", async ({ page }) => {
    const loginPage = new LoginPage(page);
    const dashboard = new DashboardPage(page);

    await loginPage.goto();
    await loginPage.login("admin@test.com", "password123");
    await loginPage.expectLoggedIn();
    await dashboard.expectWelcome("Admin");
  });

  test("invalid credentials show error", async ({ page }) => {
    const loginPage = new LoginPage(page);

    await loginPage.goto();
    await loginPage.login("wrong@test.com", "badpassword");
    await loginPage.expectError("Invalid credentials");
  });
});
```

---

## Fixtures (Shared Setup)

Custom fixtures provide reusable test context:

**fixtures/test-fixtures.ts:**

```typescript
import { test as base } from "@playwright/test";
import { LoginPage } from "../pages/LoginPage";
import { DashboardPage } from "../pages/DashboardPage";

type TestFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: DashboardPage;
};

export const test = base.extend<TestFixtures>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await use(loginPage);
  },

  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },

  authenticatedPage: async ({ page }, use) => {
    // Login before test
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login("admin@test.com", "password123");
    const dashboard = new DashboardPage(page);
    await use(dashboard);
  },
});

export { expect } from "@playwright/test";
```

**Usage:**

```typescript
import { test, expect } from "../fixtures/test-fixtures";

test("dashboard shows user data", async ({ authenticatedPage }) => {
  await authenticatedPage.expectWelcome("Admin");
});
```

---

## Parallel Execution

Playwright runs tests in parallel by default. Control it:

```typescript
// playwright.config.ts
export default defineConfig({
  fullyParallel: true,    // All tests in parallel
  workers: 4,             // 4 parallel workers
});

// Force sequential within a describe block
test.describe.configure({ mode: "serial" });
```

---

## Multi-Browser Testing

```typescript
// In playwright.config.ts
projects: [
  { name: "chrome", use: { ...devices["Desktop Chrome"] } },
  { name: "firefox", use: { ...devices["Desktop Firefox"] } },
  { name: "safari", use: { ...devices["Desktop Safari"] } },
  { name: "iphone", use: { ...devices["iPhone 14"] } },
  { name: "android", use: { ...devices["Pixel 5"] } },
],
```

Run specific project: `npx playwright test --project=firefox`

---

## Handling Authentication (Storage State)

Avoid logging in at the start of every test:

```typescript
// setup/auth.setup.ts — runs once, saves login state
import { test as setup } from "@playwright/test";

setup("authenticate", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill("admin@test.com");
  await page.getByLabel("Password").fill("password123");
  await page.getByRole("button", { name: "Sign in" }).click();
  await page.waitForURL("**/dashboard");

  // Save authentication state to file
  await page.context().storageState({ path: ".auth/user.json" });
});
```

```typescript
// playwright.config.ts
projects: [
  { name: "setup", testMatch: /.*\.setup\.ts/ },
  {
    name: "chromium",
    dependencies: ["setup"],
    use: { storageState: ".auth/user.json" },  // Reuse login
  },
],
```

Now all tests start already logged in — much faster.

---

## Retries and Flakiness

```typescript
// playwright.config.ts
export default defineConfig({
  retries: process.env.CI ? 2 : 0,  // Retry twice in CI
  use: {
    trace: "on-first-retry",   // Record trace on retry
    video: "on-first-retry",   // Record video on retry
  },
});
```

---

## Summary

- Page Object Model encapsulates selectors and actions per page
- Fixtures provide reusable test context (pre-logged-in, etc.)
- Storage state avoids repeated login flows
- Parallel execution speeds up large suites
- Multi-browser coverage with `projects` config
- Retries + traces for CI reliability

---

**Next:** [15.4 API Testing with Playwright →](15-04-API-Testing-with-Playwright)
