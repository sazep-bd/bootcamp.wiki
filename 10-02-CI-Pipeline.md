# 10.2 CI Pipeline

## A Complete CI Workflow

This pipeline runs on every PR — lint, test, build, and report:

**.github/workflows/ci.yml:**

```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Lint & Format Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check

  unit-tests:
    name: Unit & Integration Tests
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run test:coverage
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/

  e2e-tests:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [unit-tests, e2e-tests]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
```

---

## Pipeline Flow

```
PR Created/Updated
       │
       ▼
   ┌──────┐
   │ Lint │
   └──┬───┘
      │
   ┌──┴───────────────┐
   │                   │
   ▼                   ▼
┌────────┐      ┌──────────┐
│ Unit   │      │  E2E     │
│ Tests  │      │  Tests   │
└────┬───┘      └────┬─────┘
     │                │
     └───────┬────────┘
             │
             ▼
         ┌───────┐
         │ Build │
         └───────┘
```

- `needs: lint` — only runs if lint passes
- Parallel: unit and E2E tests run simultaneously
- `concurrency` cancels old runs when new commits push

---

## Branch Protection Rules

Enforce CI before merging:

1. GitHub → Repository → Settings → Branches
2. Add rule for `main` branch
3. Check "Require status checks to pass"
4. Select your CI jobs (lint, unit-tests, e2e-tests, build)
5. Check "Require branches to be up to date"

Now PRs can't be merged unless all checks pass.

---

## CI with Database

For API tests that need PostgreSQL:

```yaml
  api-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
      - run: npm run test:api
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
```

---

## Summary

- CI runs lint, tests, and build on every PR
- Use `needs` to define job dependencies
- Parallel jobs (unit + E2E) speed up the pipeline
- `concurrency` cancels outdated runs
- Branch protection enforces passing CI before merge
- Service containers provide databases for integration tests

---

**Next:** [10.3 CD Pipeline →](10-03-CD-Pipeline)
