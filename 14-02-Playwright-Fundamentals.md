# 14.2 Playwright Fundamentals

## Setup

> **Video:** [Playwright Tutorial for Beginners — Full Course](https://www.youtube.com/watch?v=wawbt1cATsk) — ProgramsBuzz

> **Video:** [Playwright in 100 Seconds](https://www.youtube.com/watch?v=wGr5rz8WGCE) — Fireship

```bash
mkdir test-automation && cd test-automation
npm init -y
npm init playwright@latest
```

When prompted:
- TypeScript: **Yes**
- Tests directory: **tests**
- GitHub Actions: **Yes**
- Install browsers: **Yes**

---

## Project Structure

```
test-automation/
├── tests/
│   └── example.spec.ts
├── playwright.config.ts
├── package.json
└── .github/workflows/playwright.yml
```

---

## Configuration

**playwright.config.ts:**

```typescript
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./tests",
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [["html"], ["list"]],
  use: {
    baseURL: "https://demo.playwright.dev/todomvc",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
    video: "on-first-retry",
  },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
    { name: "firefox", use: { ...devices["Desktop Firefox"] } },
    { name: "webkit", use: { ...devices["Desktop Safari"] } },
    { name: "mobile-chrome", use: { ...devices["Pixel 5"] } },
  ],
});
```

> **Note:** We use `https://demo.playwright.dev/todomvc` — a free, public demo app by the Playwright team. Perfect for learning without needing your own app running.

---

## Your First Test

**tests/todo.spec.ts:**

```typescript
import { test, expect } from "@playwright/test";

test("can add a todo item", async ({ page }) => {
  await page.goto("/");

  // Add a todo
  await page.getByPlaceholder("What needs to be done?").fill("Buy groceries");
  await page.getByPlaceholder("What needs to be done?").press("Enter");

  // Verify it appears
  await expect(page.getByTestId("todo-title")).toHaveText("Buy groceries");
});

test("can mark a todo as complete", async ({ page }) => {
  await page.goto("/");

  // Add a todo
  const input = page.getByPlaceholder("What needs to be done?");
  await input.fill("Learn Playwright");
  await input.press("Enter");

  // Complete it
  await page.getByRole("checkbox").click();

  // Verify it's crossed out
  await expect(page.getByTestId("todo-title")).toHaveClass(/completed/);
});
```

---

## Running Tests

```bash
# Run all tests
npx playwright test

# Run in headed mode (see the browser)
npx playwright test --headed

# Run a specific file
npx playwright test tests/todo.spec.ts

# Run a specific test by name
npx playwright test -g "can add a todo"

# Run in specific browser
npx playwright test --project=firefox

# View HTML report
npx playwright show-report
```

---

## Locators (Finding Elements)

Playwright locators are how you find elements on the page. Use them in priority order:

```typescript
// 1. By role (BEST — accessible, resilient)
page.getByRole("button", { name: "Submit" });
page.getByRole("link", { name: "Login" });
page.getByRole("heading", { name: "Welcome" });
page.getByRole("textbox", { name: "Email" });
page.getByRole("checkbox", { name: "Remember me" });

// 2. By label (for form fields)
page.getByLabel("Email address");
page.getByLabel("Password");

// 3. By placeholder
page.getByPlaceholder("Search...");

// 4. By text content
page.getByText("Add to Cart");
page.getByText(/total:/i); // Regex

// 5. By test ID (when no better option)
page.getByTestId("checkout-button");

// 6. CSS selector (last resort)
page.locator(".product-card >> button");
page.locator("#submit-form");
```

> **Note:** Avoid CSS/XPath selectors unless absolutely necessary. Role-based locators are resilient to code changes (a developer can refactor class names without breaking your tests).

---

## Actions

```typescript
// Click
await page.getByRole("button", { name: "Submit" }).click();
await page.getByRole("link", { name: "Products" }).click();

// Type / Fill
await page.getByLabel("Email").fill("user@test.com");
await page.getByLabel("Email").clear();

// Press keys
await page.getByLabel("Search").press("Enter");
await page.keyboard.press("Escape");

// Select dropdown
await page.getByLabel("Country").selectOption("US");

// Check/Uncheck
await page.getByLabel("Agree to terms").check();
await page.getByLabel("Newsletter").uncheck();

// Hover
await page.getByText("Menu").hover();

// Upload file
await page.getByLabel("Upload").setInputFiles("./test-data/resume.pdf");

// Wait for element
await page.getByText("Success").waitFor();
await page.waitForURL("**/dashboard");
```

---

## Assertions

```typescript
// Visibility
await expect(page.getByText("Welcome")).toBeVisible();
await expect(page.getByText("Error")).not.toBeVisible();

// Text content
await expect(page.getByRole("heading")).toHaveText("Dashboard");
await expect(page.getByRole("heading")).toContainText("Dash");

// Count
await expect(page.getByRole("listitem")).toHaveCount(5);

// Attributes
await expect(page.getByRole("button")).toBeEnabled();
await expect(page.getByRole("button")).toBeDisabled();
await expect(page.getByRole("checkbox")).toBeChecked();

// URL
await expect(page).toHaveURL(/.*dashboard/);

// Page title
await expect(page).toHaveTitle("My App - Dashboard");

// Input value
await expect(page.getByLabel("Email")).toHaveValue("user@test.com");

// CSS class
await expect(page.locator(".alert")).toHaveClass(/success/);
```

---

## Test Hooks

```typescript
import { test, expect } from "@playwright/test";

test.describe("Todo App", () => {
  test.beforeEach(async ({ page }) => {
    // Runs before every test
    await page.goto("/");
  });

  test.afterEach(async ({ page }) => {
    // Cleanup after each test
  });

  test("adds todo", async ({ page }) => {
    // ...
  });

  test("deletes todo", async ({ page }) => {
    // ...
  });
});
```

---

## Practice Exercise

Write tests against `https://demo.playwright.dev/todomvc`:

1. Add 3 todo items and verify count shows "3 items left"
2. Complete one item and verify count changes to "2 items left"
3. Click "Active" filter and verify only incomplete items show
4. Click "Completed" filter and verify only completed items show
5. Click "Clear completed" and verify completed items are removed

---

## Summary

- `npm init playwright@latest` sets up everything
- Use role-based locators (`getByRole`, `getByLabel`) first
- `await expect(...)` for assertions (auto-waits!)
- `npx playwright test --headed` to watch tests run
- `npx playwright show-report` for HTML results

---

**Next:** [15.3 Playwright Advanced →](14-03-Playwright-Advanced)
