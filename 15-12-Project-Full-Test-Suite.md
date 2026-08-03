# 15.12 Project: Full Test Suite

## Overview

Build a complete, production-ready test automation framework. This project combines everything from Section 15 into a single repository you can show employers.

**Target app:** https://demo.playwright.dev/todomvc (free, public, always available)

---

## Project Structure

```
test-automation-framework/
├── tests/
│   ├── e2e/
│   │   ├── todo-crud.spec.ts
│   │   ├── todo-filters.spec.ts
│   │   └── todo-persistence.spec.ts
│   ├── api/
│   │   ├── users.spec.ts
│   │   └── posts.spec.ts
│   ├── visual/
│   │   └── screenshots.spec.ts
│   ├── accessibility/
│   │   └── a11y-scan.spec.ts
│   └── performance/
│       └── load-test.js
├── pages/
│   ├── TodoPage.ts
│   └── BasePage.ts
├── fixtures/
│   ├── test-data.ts
│   └── test-fixtures.ts
├── features/
│   └── todo.feature
├── step-definitions/
│   └── todo.steps.ts
├── reports/
│   └── .gitkeep
├── .github/
│   └── workflows/
│       └── test-pipeline.yml
├── playwright.config.ts
├── cucumber.js
├── package.json
├── tsconfig.json
└── README.md
```

---

## Step 1: Setup

```bash
mkdir test-automation-framework && cd test-automation-framework
npm init -y
npm init playwright@latest
npm install -D @faker-js/faker @axe-core/playwright zod allure-playwright allure-commandline @cucumber/cucumber ts-node
```

---

## Step 2: Page Objects

**pages/BasePage.ts:**

```typescript
import { Page } from "@playwright/test";

export class BasePage {
  constructor(protected page: Page) {}

  async navigateTo(path: string) {
    await this.page.goto(path);
  }

  async getTitle() {
    return this.page.title();
  }
}
```

**pages/TodoPage.ts:**

```typescript
import { Page, Locator, expect } from "@playwright/test";
import { BasePage } from "./BasePage";

export class TodoPage extends BasePage {
  readonly input: Locator;
  readonly todoItems: Locator;
  readonly todoCount: Locator;
  readonly clearCompleted: Locator;

  constructor(page: Page) {
    super(page);
    this.input = page.getByPlaceholder("What needs to be done?");
    this.todoItems = page.getByTestId("todo-title");
    this.todoCount = page.getByTestId("todo-count");
    this.clearCompleted = page.getByRole("button", { name: "Clear completed" });
  }

  async goto() {
    await this.navigateTo("/");
  }

  async addTodo(text: string) {
    await this.input.fill(text);
    await this.input.press("Enter");
  }

  async addMultiple(items: string[]) {
    for (const item of items) {
      await this.addTodo(item);
    }
  }

  async toggleTodo(index: number) {
    await this.page.getByRole("checkbox").nth(index).click();
  }

  async filterBy(filter: "All" | "Active" | "Completed") {
    await this.page.getByRole("link", { name: filter }).click();
  }

  async expectCount(count: number) {
    await expect(this.todoItems).toHaveCount(count);
  }

  async expectItemsLeft(count: number) {
    await expect(this.todoCount).toContainText(`${count}`);
  }
}
```

---

## Step 3: E2E Tests

**tests/e2e/todo-crud.spec.ts:**

```typescript
import { test, expect } from "@playwright/test";
import { TodoPage } from "../../pages/TodoPage";

test.describe("Todo CRUD Operations", () => {
  let todoPage: TodoPage;

  test.beforeEach(async ({ page }) => {
    todoPage = new TodoPage(page);
    await todoPage.goto();
  });

  test("add a single todo", async () => {
    await todoPage.addTodo("Buy milk");
    await todoPage.expectCount(1);
    await todoPage.expectItemsLeft(1);
  });

  test("add multiple todos", async () => {
    await todoPage.addMultiple(["Task 1", "Task 2", "Task 3"]);
    await todoPage.expectCount(3);
    await todoPage.expectItemsLeft(3);
  });

  test("mark todo as complete", async () => {
    await todoPage.addTodo("Complete me");
    await todoPage.toggleTodo(0);
    await todoPage.expectItemsLeft(0);
  });

  test("filter active and completed", async () => {
    await todoPage.addMultiple(["Active item", "Completed item"]);
    await todoPage.toggleTodo(1);

    await todoPage.filterBy("Active");
    await todoPage.expectCount(1);

    await todoPage.filterBy("Completed");
    await todoPage.expectCount(1);

    await todoPage.filterBy("All");
    await todoPage.expectCount(2);
  });

  test("clear completed removes done items", async () => {
    await todoPage.addMultiple(["Keep", "Remove"]);
    await todoPage.toggleTodo(1);
    await todoPage.clearCompleted.click();
    await todoPage.expectCount(1);
  });
});
```

---

## Step 4: API Tests

**tests/api/users.spec.ts:**

```typescript
import { test, expect } from "@playwright/test";

const BASE = "https://reqres.in/api";

test.describe("Users API", () => {
  test("list users", async ({ request }) => {
    const res = await request.get(`${BASE}/users?page=1`);
    expect(res.status()).toBe(200);
    const body = await res.json();
    expect(body.data.length).toBeGreaterThan(0);
  });

  test("create user", async ({ request }) => {
    const res = await request.post(`${BASE}/users`, {
      data: { name: "QA Bot", job: "Automation Engineer" },
    });
    expect(res.status()).toBe(201);
    const body = await res.json();
    expect(body.name).toBe("QA Bot");
  });

  test("user not found", async ({ request }) => {
    const res = await request.get(`${BASE}/users/999`);
    expect(res.status()).toBe(404);
  });
});
```

---

## Step 5: Visual + Accessibility Tests

**tests/visual/screenshots.spec.ts:**

```typescript
import { test, expect } from "@playwright/test";

test("todo app visual baseline", async ({ page }) => {
  await page.goto("https://demo.playwright.dev/todomvc");
  await expect(page).toHaveScreenshot("todo-empty.png");
});
```

**tests/accessibility/a11y-scan.spec.ts:**

```typescript
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("todo app accessibility", async ({ page }) => {
  await page.goto("https://demo.playwright.dev/todomvc");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

---

## Step 6: CI Pipeline

**.github/workflows/test-pipeline.yml:**

```yaml
name: Test Automation Pipeline

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 6 * * *"
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps

      - name: Run all tests
        run: npx playwright test
        continue-on-error: true

      - name: Generate Allure report
        if: always()
        run: npx allure generate allure-results --clean -o allure-report

      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: |
            allure-report/
            playwright-report/
```

---

## Step 7: README

Your `README.md` should document:
- What the framework tests
- How to install and run locally
- How to add new tests
- CI/CD setup instructions
- Report locations

This README is what hiring managers read first.

---

## What Makes This Portfolio-Worthy

- Multiple test types (E2E, API, visual, a11y, performance)
- Page Object Model (professional architecture)
- TypeScript (industry standard)
- CI/CD pipeline (automated, scheduled)
- Reports hosted and accessible
- Real tests against public apps (anyone can clone and run)
- Clean folder structure with separation of concerns

---

## Track 2 Checklist ✅

- [ ] Playwright installed and configured
- [ ] E2E tests with Page Object Model
- [ ] API testing with schema validation
- [ ] BDD scenarios with Cucumber
- [ ] Visual regression baselines
- [ ] Performance testing with k6
- [ ] Test data management (factories, fixtures)
- [ ] CI/CD pipeline running on GitHub Actions
- [ ] Allure reports hosted on GitHub Pages
- [ ] Accessibility scanning with axe-core
- [ ] Complete framework in your public GitHub repo

---

**Congratulations!** You've built a professional test automation framework. Your GitHub repo is now your portfolio — share it in job applications.

Go back to the [Home](Home) page to explore other sections.
