# 14.6 Visual Regression Testing

## What is Visual Regression Testing?

It detects unintended visual changes by comparing screenshots against approved baselines. Catches CSS bugs, layout shifts, and styling regressions that functional tests miss.

> **Video:** [Visual Testing with Playwright](https://www.youtube.com/watch?v=1KfTuSCpfgo) — Playwright Official

---

## Built-in Playwright Screenshot Comparison

Playwright has visual testing built in — no extra tools needed:

```typescript
import { test, expect } from "@playwright/test";

test("homepage matches snapshot", async ({ page }) => {
  await page.goto("https://demo.playwright.dev/todomvc");
  await expect(page).toHaveScreenshot("homepage.png");
});

test("login form visual", async ({ page }) => {
  await page.goto("https://practicetestautomation.com/practice-test-login/");
  await expect(page.locator("form")).toHaveScreenshot("login-form.png");
});
```

### First Run (creates baselines)

```bash
npx playwright test --update-snapshots
```

This saves screenshots in `tests/__snapshots__/`. Commit them to Git.

### Subsequent Runs (compare against baseline)

```bash
npx playwright test
```

If pixels differ beyond threshold → test fails with a diff image.

---

## Configuration

```typescript
// playwright.config.ts
export default defineConfig({
  expect: {
    toHaveScreenshot: {
      maxDiffPixelRatio: 0.01,  // Allow 1% pixel difference
      threshold: 0.2,            // Color sensitivity (0 = exact, 1 = any)
      animations: "disabled",    // Freeze animations for consistent shots
    },
  },
});
```

---

## Full-Page vs Element Screenshots

```typescript
// Full page
await expect(page).toHaveScreenshot("full-page.png", { fullPage: true });

// Specific element only
const header = page.locator("header");
await expect(header).toHaveScreenshot("header.png");

// With mask (hide dynamic content like timestamps)
await expect(page).toHaveScreenshot("dashboard.png", {
  mask: [page.locator(".timestamp"), page.locator(".avatar")],
});
```

---

## Handling Dynamic Content

Dynamic data causes false failures. Solutions:

```typescript
// 1. Mask dynamic elements
await expect(page).toHaveScreenshot({
  mask: [page.locator("[data-testid='current-time']")],
});

// 2. Wait for content to stabilize
await page.waitForLoadState("networkidle");
await expect(page).toHaveScreenshot();

// 3. Freeze animations
await page.emulateMedia({ reducedMotion: "reduce" });

// 4. Mock dynamic data
await page.route("**/api/users", (route) => {
  route.fulfill({ json: { data: [{ name: "Alice", avatar: "/static/alice.png" }] } });
});
```

---

## Updating Baselines

When a visual change is intentional:

```bash
# Update all snapshots
npx playwright test --update-snapshots

# Review diffs in the HTML report
npx playwright show-report
```

Review the changes, then commit the updated snapshots.

---

## CI Integration

```yaml
- name: Run visual tests
  run: npx playwright test tests/visual/

- name: Upload diffs on failure
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: visual-diffs
    path: test-results/
```

---

## Summary

- Visual testing catches CSS/layout bugs functional tests miss
- Playwright has built-in screenshot comparison (`toHaveScreenshot`)
- First run creates baselines; subsequent runs compare against them
- Mask dynamic content (timestamps, avatars) to avoid false failures
- Update baselines intentionally when UI changes are approved

---

**Next:** [15.7 Performance Testing with k6 →](14-07-Performance-Testing-k6)
