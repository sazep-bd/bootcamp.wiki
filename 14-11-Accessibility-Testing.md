# 14.11 Accessibility Testing

## What is Accessibility Testing?

Accessibility (a11y) testing ensures your application is usable by people with disabilities — screen reader users, keyboard-only users, people with low vision, etc.

> **Video:** [Automated Accessibility Testing](https://www.youtube.com/watch?v=IADSsClWVtA) — Deque Systems

> **Note:** Automated tools catch ~30-40% of accessibility issues. Full WCAG compliance requires manual testing with assistive technologies and expert review. But automating the detectable issues is a huge win — it catches low-hanging fruit on every commit.

---

## axe-core + Playwright

**axe-core** is the industry-standard accessibility engine (used by Google, Microsoft, gov.uk). We integrate it with Playwright:

```bash
npm install -D @axe-core/playwright
```

---

## Basic Accessibility Test

```typescript
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("homepage has no accessibility violations", async ({ page }) => {
  await page.goto("https://demo.playwright.dev/todomvc");

  const results = await new AxeBuilder({ page }).analyze();

  expect(results.violations).toEqual([]);
});
```

If violations are found, the test fails with details:
```
- color-contrast: 3 elements have insufficient color contrast
- label: 1 form element has no accessible label
- image-alt: 2 images have no alt text
```

---

## Targeting Specific Rules/Areas

```typescript
// Only check specific rules
const results = await new AxeBuilder({ page })
  .withRules(["color-contrast", "label", "image-alt"])
  .analyze();

// Exclude known issues (temporary)
const results = await new AxeBuilder({ page })
  .exclude(".third-party-widget") // Skip elements you don't control
  .analyze();

// Only check a section of the page
const results = await new AxeBuilder({ page })
  .include("#main-content")
  .analyze();

// Check against specific WCAG level
const results = await new AxeBuilder({ page })
  .withTags(["wcag2a", "wcag2aa", "wcag21aa"])
  .analyze();
```

---

## Full Page Scan Across Routes

```typescript
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

const pages = [
  { name: "Home", url: "/" },
  { name: "Login", url: "/login" },
  { name: "Products", url: "/products" },
  { name: "About", url: "/about" },
];

for (const { name, url } of pages) {
  test(`${name} page has no a11y violations`, async ({ page }) => {
    await page.goto(url);
    const results = await new AxeBuilder({ page }).analyze();

    // Log violations for debugging
    if (results.violations.length > 0) {
      console.log(`${name} violations:`, JSON.stringify(results.violations, null, 2));
    }

    expect(results.violations).toHaveLength(0);
  });
}
```

---

## Generating an Accessibility Report

```typescript
test("generate a11y report", async ({ page }) => {
  await page.goto("/");
  const results = await new AxeBuilder({ page }).analyze();

  // Write detailed report to file
  const report = {
    url: page.url(),
    timestamp: new Date().toISOString(),
    violations: results.violations.map(v => ({
      rule: v.id,
      impact: v.impact,
      description: v.description,
      helpUrl: v.helpUrl,
      elements: v.nodes.map(n => n.html),
    })),
    passes: results.passes.length,
    incomplete: results.incomplete.length,
  };

  const fs = await import("fs");
  fs.writeFileSync("reports/a11y-report.json", JSON.stringify(report, null, 2));
});
```

---

## CI Integration

```yaml
- name: Run accessibility tests
  run: npx playwright test tests/accessibility/

- name: Upload a11y report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: accessibility-report
    path: reports/a11y-report.json
```

---

## Common Violations to Watch For

| Rule | Impact | What it means |
|------|--------|---------------|
| `color-contrast` | Serious | Text too hard to read against background |
| `label` | Critical | Form input has no accessible label |
| `image-alt` | Critical | Image has no alt text |
| `heading-order` | Moderate | Headings skip levels (h1 → h3) |
| `link-name` | Serious | Link has no accessible name |
| `button-name` | Critical | Button has no accessible name |
| `aria-hidden-focus` | Serious | Focusable element hidden from screen readers |

---

## Summary

- axe-core catches ~30-40% of accessibility issues automatically
- Integrate with Playwright for zero-config a11y testing
- Scan all routes, not just the homepage
- WCAG 2.1 AA is the standard most companies target
- CI integration catches regressions on every PR
- Automated tests complement (but don't replace) manual a11y audits

---

**Next:** [15.12 Project: Full Test Suite →](14-12-Project-Full-Test-Suite)
