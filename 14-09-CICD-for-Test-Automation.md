# 14.9 CI/CD for Test Automation

## Why CI/CD for Tests?

Running tests manually is error-prone and slow. CI/CD runs your entire test suite automatically on every code change, on a schedule, or on demand.

> **Video:** [GitHub Actions for Test Automation](https://www.youtube.com/watch?v=R8_veQiYBjI) — freeCodeCamp

---

## Complete Test Pipeline

**.github/workflows/test-automation.yml:**

```yaml
name: Test Automation

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 6 * * *"  # Daily at 6 AM UTC
  workflow_dispatch:       # Manual trigger button

jobs:
  api-tests:
    name: API Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright test tests/api/
      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: api-test-results
          path: playwright-report/

  e2e-tests:
    name: E2E Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test tests/e2e/
      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: e2e-test-results
          path: |
            playwright-report/
            test-results/

  visual-tests:
    name: Visual Regression
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test tests/visual/
      - name: Upload diffs
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: visual-diffs
          path: test-results/

  performance-tests:
    name: Performance Tests
    runs-on: ubuntu-latest
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    steps:
      - uses: actions/checkout@v4
      - name: Run k6 load test
        uses: grafana/k6-action@v0.3.1
        with:
          filename: tests/performance/load-test.js
```

---

## Parallel Execution with Sharding

Split tests across multiple machines for speed:

```yaml
e2e-tests:
  strategy:
    matrix:
      shard: [1, 2, 3, 4]  # 4 parallel shards
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 20
        cache: npm
    - run: npm ci
    - run: npx playwright install --with-deps
    - run: npx playwright test --shard=${{ matrix.shard }}/4
```

4 machines run 1/4 of tests each → 4x faster.

---

## Scheduled Test Runs

Run full regression nightly:

```yaml
on:
  schedule:
    - cron: "0 2 * * *"   # 2 AM daily
    - cron: "0 8 * * 1"   # Monday 8 AM (weekly full suite)
```

---

## Environment-Based Testing

```yaml
jobs:
  test-staging:
    runs-on: ubuntu-latest
    environment: staging
    env:
      BASE_URL: ${{ vars.STAGING_URL }}
      API_KEY: ${{ secrets.STAGING_API_KEY }}
    steps:
      - run: npx playwright test
        env:
          BASE_URL: ${{ env.BASE_URL }}

  test-production:
    runs-on: ubuntu-latest
    environment: production
    needs: test-staging  # Only after staging passes
    env:
      BASE_URL: ${{ vars.PRODUCTION_URL }}
    steps:
      - run: npx playwright test tests/smoke/
```

---

## Slack Notifications on Failure

```yaml
  - name: Notify Slack on failure
    if: failure()
    uses: 8398a7/action-slack@v3
    with:
      status: ${{ job.status }}
      text: "Test suite FAILED on ${{ github.ref_name }}"
      fields: repo,message,commit,author
    env:
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Storing Test Artifacts

Reports, screenshots, and videos are uploaded as artifacts:

```yaml
- name: Upload test report
  if: always()  # Upload even on failure
  uses: actions/upload-artifact@v4
  with:
    name: test-report-${{ github.run_number }}
    path: playwright-report/
    retention-days: 30
```

Download from: Actions → Run → Artifacts section.

---

## Summary

- CI runs tests automatically on push, PR, schedule, or manual trigger
- Parallel sharding splits tests across machines (4x+ faster)
- Scheduled runs catch regressions from environment changes
- Upload artifacts (reports, screenshots) for debugging
- Slack/email notifications on failure
- Environment configs switch between staging/production

---

**Next:** [15.10 Test Reporting and Dashboards →](14-10-Test-Reporting-Dashboards)
