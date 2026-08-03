# 15.5 BDD with Cucumber + Playwright

## Why BDD for Testers?

**BDD** (Behavior-Driven Development) writes test scenarios in plain English (Gherkin). As a manual tester, you already think in scenarios — BDD lets you express them in a way that's both executable AND readable by stakeholders.

> **Video:** [Cucumber BDD with Playwright](https://www.youtube.com/watch?v=bfWXNLqKlvA) — Automation Step by Step

> **Video:** [BDD Explained — Gherkin, Cucumber](https://www.youtube.com/watch?v=gkZ64_5dg-0) — Naveen AutomationLabs

---

## Setup

```bash
npm install -D @cucumber/cucumber @playwright/test ts-node
```

**cucumber.js:**

```javascript
export default {
  default: {
    paths: ["features/**/*.feature"],
    requireModule: ["ts-node/register"],
    require: ["step-definitions/**/*.ts", "support/**/*.ts"],
    format: ["progress", "html:reports/cucumber-report.html"],
    publishQuiet: true,
  },
};
```

Add script:
```json
"scripts": {
  "test:bdd": "cucumber-js"
}
```

---

## Writing Feature Files

**features/login.feature:**

```gherkin
Feature: User Login

  As a registered user
  I want to log in to the application
  So that I can access my account

  Background:
    Given I am on the login page

  Scenario: Successful login with valid credentials
    When I enter "eve.holt@reqres.in" as email
    And I enter "cityslicka" as password
    And I click the login button
    Then I should be redirected to the dashboard
    And I should see a welcome message

  Scenario: Login fails with wrong password
    When I enter "eve.holt@reqres.in" as email
    And I enter "wrongpassword" as password
    And I click the login button
    Then I should see an error message "Invalid credentials"
    And I should remain on the login page

  Scenario Outline: Login validation
    When I enter "<email>" as email
    And I enter "<password>" as password
    And I click the login button
    Then I should see an error message "<error>"

    Examples:
      | email              | password  | error              |
      |                    | pass123   | Email is required  |
      | user@test.com      |           | Password is required |
      | invalid-email      | pass123   | Invalid email format |
```

**features/search.feature:**

```gherkin
Feature: Product Search

  Scenario: Search returns matching results
    Given I am on the homepage
    When I search for "laptop"
    Then I should see search results
    And each result should contain "laptop" in the title

  Scenario: Empty search shows all products
    Given I am on the homepage
    When I search for ""
    Then I should see all products

  Scenario: No results found
    Given I am on the homepage
    When I search for "xyznonexistent123"
    Then I should see "No results found" message
```

---

## Writing Step Definitions

**step-definitions/login.steps.ts:**

```typescript
import { Given, When, Then, Before, After } from "@cucumber/cucumber";
import { chromium, Browser, Page, expect } from "@playwright/test";

let browser: Browser;
let page: Page;

Before(async () => {
  browser = await chromium.launch();
  const context = await browser.newContext();
  page = await context.newPage();
});

After(async () => {
  await browser.close();
});

Given("I am on the login page", async () => {
  await page.goto("https://practicetestautomation.com/practice-test-login/");
});

When("I enter {string} as email", async (email: string) => {
  await page.getByLabel("Username").fill(email);
});

When("I enter {string} as password", async (password: string) => {
  await page.getByLabel("Password").fill(password);
});

When("I click the login button", async () => {
  await page.getByRole("button", { name: "Submit" }).click();
});

Then("I should be redirected to the dashboard", async () => {
  await page.waitForURL("**/logged-in-successfully/");
});

Then("I should see a welcome message", async () => {
  await expect(page.getByText("Congratulations")).toBeVisible();
});

Then("I should see an error message {string}", async (message: string) => {
  await expect(page.getByText(message)).toBeVisible();
});

Then("I should remain on the login page", async () => {
  await expect(page).toHaveURL(/.*login/);
});
```

---

## Reusable Step Patterns

```typescript
// Generic steps that work across features
When("I click on {string}", async (text: string) => {
  await page.getByRole("link", { name: text }).or(
    page.getByRole("button", { name: text })
  ).click();
});

Then("I should see {string}", async (text: string) => {
  await expect(page.getByText(text)).toBeVisible();
});

Then("I should not see {string}", async (text: string) => {
  await expect(page.getByText(text)).not.toBeVisible();
});

Then("the page title should be {string}", async (title: string) => {
  await expect(page).toHaveTitle(title);
});
```

---

## Data Tables in Gherkin

```gherkin
Scenario: Add multiple items to cart
  Given I am on the products page
  When I add the following items to cart:
    | product        | quantity |
    | Laptop Pro     | 1        |
    | USB-C Cable    | 3        |
    | Mouse Pad      | 2        |
  Then the cart should have 3 items
  And the cart total should be correct
```

```typescript
When("I add the following items to cart:", async (dataTable) => {
  const items = dataTable.hashes(); // [{ product: "Laptop Pro", quantity: "1" }, ...]
  for (const item of items) {
    await page.getByText(item.product).click();
    await page.getByLabel("Quantity").fill(item.quantity);
    await page.getByRole("button", { name: "Add to Cart" }).click();
  }
});
```

---

## Living Documentation

BDD scenarios serve as documentation that's always up to date (because they run as tests). Share the feature files with:
- Product managers (they can read Gherkin)
- New team members (understand the app through scenarios)
- Stakeholders (acceptance criteria are the tests)

---

## Summary

- BDD bridges manual testing language with automated execution
- Gherkin (Given/When/Then) is readable by non-technical stakeholders
- Cucumber runs Gherkin scenarios by matching step definitions
- Scenario Outlines + Examples enable data-driven testing
- Feature files double as living documentation

---

**Next:** [15.6 Visual Regression Testing →](15-06-Visual-Regression-Testing)
