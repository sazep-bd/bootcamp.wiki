# 8.7 Test Coverage and Reporting

## What is Test Coverage?

Test coverage measures how much of your code is executed by tests. It shows gaps — code paths that no test exercises.

---

## Setup Coverage with Vitest

```bash
npm install -D @vitest/coverage-v8
```

**vitest.config.js:**

```javascript
export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      reporter: ["text", "html", "lcov"],
      include: ["src/**/*.{js,jsx}"],
      exclude: ["src/test/**", "**/*.test.*", "**/node_modules/**"],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 75,
        statements: 80,
      },
    },
  },
});
```

**package.json scripts:**

```json
"scripts": {
  "test": "vitest run",
  "test:coverage": "vitest run --coverage",
  "test:watch": "vitest"
}
```

Run: `npm run test:coverage`

---

## Reading Coverage Reports

Terminal output:

```
----------|---------|----------|---------|---------|
File      | % Stmts | % Branch | % Funcs | % Lines |
----------|---------|----------|---------|---------|
All files |   85.7  |    78.3  |   90.0  |   85.7  |
 cart.js  |  100.0  |   100.0  |  100.0  |  100.0  |
 auth.js  |   72.0  |    60.0  |   80.0  |   72.0  |
 posts.js |   88.0  |    82.0  |   90.0  |   88.0  |
----------|---------|----------|---------|---------|
```

| Metric | What it measures |
|--------|-----------------|
| **Statements** | % of statements executed |
| **Branches** | % of if/else paths taken |
| **Functions** | % of functions called |
| **Lines** | % of lines executed |

The HTML report (`coverage/index.html`) shows highlighted source code — green = covered, red = not covered.

---

## Setting Thresholds

Fail the build if coverage drops below targets:

```javascript
thresholds: {
  lines: 80,
  functions: 80,
  branches: 75,
  statements: 80,
}
```

**Recommended minimums:**
- New projects: Start at 70-80%
- Mature projects: 80-90%
- Critical code (auth, payments): 90%+

Don't chase 100% — it leads to brittle tests on trivial code.

---

## Coverage in CI

Add to your GitHub Actions workflow:

```yaml
- name: Run tests with coverage
  run: npm run test:coverage

- name: Upload coverage report
  uses: actions/upload-artifact@v4
  with:
    name: coverage-report
    path: coverage/
```

---

## Playwright Test Reports

Playwright generates HTML reports automatically:

```bash
npx playwright test
npx playwright show-report
```

The report shows:
- Pass/fail status per test
- Screenshots on failure
- Traces (step-by-step recording)
- Duration per test

---

## Combining All Reports

A complete testing dashboard for your project:

```json
"scripts": {
  "test": "vitest run",
  "test:coverage": "vitest run --coverage",
  "test:e2e": "playwright test",
  "test:bdd": "cucumber-js",
  "test:all": "npm run test:coverage && npm run test:e2e"
}
```

---

## What to Cover vs What to Skip

| Cover thoroughly | Don't obsess over |
|-----------------|-------------------|
| Business logic | Configuration files |
| Auth/security code | Generated code |
| Data transformations | Simple getters |
| Error handling paths | Third-party wrappers |
| Edge cases | UI layout details |

---

## Section 8 Checklist ✅

- [ ] Understand the testing pyramid and test types
- [ ] Unit tests with Vitest (functions, mocking)
- [ ] Component tests with React Testing Library
- [ ] API tests with Supertest
- [ ] E2E tests with Playwright
- [ ] BDD scenarios with Cucumber
- [ ] Coverage reports and thresholds

---

**Next:** [9.1 ESLint Setup →](09-01-ESLint-Setup)
