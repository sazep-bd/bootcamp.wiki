# 8.6 BDD with Cucumber

## What is BDD?

**BDD** (Behavior-Driven Development) writes tests in plain English that non-technical people can understand. It bridges the gap between business requirements and test code.

---

## What is Cucumber?

**Cucumber** is a BDD framework that uses **Gherkin** syntax — structured English to describe behavior:

```gherkin
Feature: User Login
  As a registered user
  I want to log in to the application
  So that I can access my dashboard

  Scenario: Successful login
    Given I am on the login page
    When I enter "alice@example.com" as email
    And I enter "password123" as password
    And I click the "Login" button
    Then I should be redirected to the dashboard
    And I should see "Welcome, Alice"
```

---

## Setup

```bash
npm install -D @cucumber/cucumber @playwright/test
```

Create folder structure:

```
tests/
├── features/
│   ├── login.feature
│   └── posts.feature
├── step-definitions/
│   ├── login.steps.js
│   └── common.steps.js
└── support/
    └── world.js
```

**cucumber.js** (config in project root):

```javascript
export default {
  default: {
    paths: ["tests/features/**/*.feature"],
    require: ["tests/step-definitions/**/*.js", "tests/support/**/*.js"],
    format: ["progress", "html:reports/cucumber.html"],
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

## Feature Files

**tests/features/login.feature:**

```gherkin
Feature: User Authentication

  Scenario: Successful login with valid credentials
    Given I am on the login page
    When I fill in "Email" with "alice@test.com"
    And I fill in "Password" with "password123"
    And I click "Login"
    Then I should be on the homepage
    And I should see "Welcome, Alice"

  Scenario: Failed login with wrong password
    Given I am on the login page
    When I fill in "Email" with "alice@test.com"
    And I fill in "Password" with "wrongpass"
    And I click "Login"
    Then I should see "Invalid email or password"
    And I should still be on the login page

  Scenario: Login form validation
    Given I am on the login page
    When I click "Login" without filling any fields
    Then I should see "Email is required"
```

**tests/features/posts.feature:**

```gherkin
Feature: Blog Posts

  Background:
    Given I am logged in as "alice@test.com"

  Scenario: Creating a new blog post
    Given I am on the new post page
    When I fill in "Title" with "My BDD Post"
    And I fill in "Content" with "Testing with Cucumber"
    And I click "Publish"
    Then I should be on the posts page
    And I should see "My BDD Post" in the post list

  Scenario: Viewing a blog post
    Given there is a post titled "Test Post"
    When I click on "Test Post"
    Then I should see the post content
    And I should see the author name

  Scenario Outline: Post validation
    Given I am on the new post page
    When I fill in "Title" with "<title>"
    And I fill in "Content" with "<content>"
    And I click "Publish"
    Then I should see "<error>"

    Examples:
      | title | content | error               |
      |       | Hello   | Title is required   |
      | Hi    |         | Content is required |
```

---

## Step Definitions

**tests/step-definitions/login.steps.js:**

```javascript
import { Given, When, Then } from "@cucumber/cucumber";
import { expect } from "@playwright/test";

Given("I am on the login page", async function () {
  await this.page.goto("/login");
});

When("I fill in {string} with {string}", async function (label, value) {
  await this.page.getByLabel(label).fill(value);
});

When("I click {string}", async function (buttonText) {
  await this.page.getByRole("button", { name: buttonText }).click();
});

When("I click {string} without filling any fields", async function (buttonText) {
  await this.page.getByRole("button", { name: buttonText }).click();
});

Then("I should be on the homepage", async function () {
  await expect(this.page).toHaveURL("/");
});

Then("I should see {string}", async function (text) {
  await expect(this.page.getByText(text)).toBeVisible();
});

Then("I should still be on the login page", async function () {
  await expect(this.page).toHaveURL("/login");
});
```

**tests/step-definitions/common.steps.js:**

```javascript
import { Given } from "@cucumber/cucumber";

Given("I am logged in as {string}", async function (email) {
  await this.page.goto("/login");
  await this.page.getByLabel("Email").fill(email);
  await this.page.getByLabel("Password").fill("password123");
  await this.page.getByRole("button", { name: "Login" }).click();
  await this.page.waitForURL("/");
});
```

---

## World Setup (Browser Context)

**tests/support/world.js:**

```javascript
import { setWorldConstructor, Before, After } from "@cucumber/cucumber";
import { chromium } from "@playwright/test";

class CustomWorld {
  async openBrowser() {
    this.browser = await chromium.launch();
    this.context = await this.browser.newContext();
    this.page = await this.context.newPage();
  }

  async closeBrowser() {
    await this.browser?.close();
  }
}

setWorldConstructor(CustomWorld);

Before(async function () {
  await this.openBrowser();
});

After(async function () {
  await this.closeBrowser();
});
```

---

## Gherkin Keywords

| Keyword | Purpose |
|---------|---------|
| `Feature` | Describes the feature being tested |
| `Scenario` | A specific test case |
| `Given` | Setup / preconditions |
| `When` | Action the user takes |
| `Then` | Expected outcome |
| `And` / `But` | Additional steps |
| `Background` | Steps that run before every scenario |
| `Scenario Outline` | Template with multiple examples |
| `Examples` | Data table for Scenario Outline |

---

## When to Use BDD

- Requirements are discussed with non-technical stakeholders
- Complex business logic needs documentation
- Acceptance criteria need to be testable
- Team wants living documentation

**You don't need BDD for everything** — use it for critical user journeys and business rules.

---

## Summary

- BDD writes tests as plain English scenarios
- Cucumber uses Gherkin syntax (Given/When/Then)
- Feature files describe behavior; step definitions implement it
- Scenario Outlines allow data-driven tests
- Combine with Playwright for browser automation
- Best for critical business flows that need stakeholder validation

---

**Next:** [8.7 Test Coverage and Reporting →](08-07-Test-Coverage-and-Reporting)
