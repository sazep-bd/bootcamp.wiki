# 15.10 Test Reporting and Dashboards

## Why Reports Matter

Test results need to be visible to the whole team — developers, PMs, stakeholders. Good reports answer: "What passed? What failed? What's the trend?"

> **Video:** [Allure Report with Playwright](https://www.youtube.com/watch?v=e-3VCuRrJU8) — Automation Step by Step

---

## Playwright HTML Report (Built-in)

```typescript
// playwright.config.ts
reporter: [
  ["html", { open: "never", outputFolder: "reports/playwright" }],
  ["list"],
],
```

```bash
npx playwright test
npx playwright show-report reports/playwright
```

Shows: pass/fail, duration, screenshots, videos, traces per test.

---

## Allure Reports (Industry Standard)

**Allure** generates beautiful, interactive reports with history, trends, and categories.

### Setup

```bash
npm install -D allure-playwright allure-commandline
```

**playwright.config.ts:**

```typescript
reporter: [
  ["allure-playwright", { outputFolder: "allure-results" }],
  ["html"],
],
```

### Generate Report

```bash
npx playwright test
npx allure generate allure-results --clean -o allure-report
npx allure open allure-report
```

### Allure Features

- Test history (pass/fail trend over time)
- Categories (group failures by type)
- Suites and packages view
- Attachments (screenshots, videos, logs)
- Duration timeline
- Retries visualization

---

## Hosting Reports on GitHub Pages (Free)

Make reports accessible via URL — anyone can view them.

### Step 1: Enable GitHub Pages

Repository → Settings → Pages → Source: "GitHub Actions"

### Step 2: Publish Report in CI

```yaml
name: Test & Report

on:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * *"

permissions:
  contents: read
  pages: write
  id-token: write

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
      - run: npx playwright test
        continue-on-error: true

      - name: Generate Allure report
        run: |
          npx allure generate allure-results --clean -o allure-report

      - name: Upload to GitHub Pages
        uses: actions/upload-pages-artifact@v3
        with:
          path: allure-report/

  deploy-report:
    needs: test
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Your report is now live at: `https://YOUR-USERNAME.github.io/test-automation/`

Share this URL with your team.

---

## Allure Report with History

Preserve history across runs by downloading previous results:

```yaml
- name: Download previous results
  uses: actions/checkout@v4
  with:
    ref: gh-pages
    path: gh-pages
  continue-on-error: true

- name: Copy history
  run: |
    cp -r gh-pages/history allure-results/history || true

- name: Generate report with history
  run: npx allure generate allure-results --clean -o allure-report
```

Now the report shows pass/fail trends over time.

---

## Slack Reporting Summary

Send a test summary to Slack after each run:

```yaml
- name: Post results to Slack
  if: always()
  uses: 8398a7/action-slack@v3
  with:
    status: custom
    custom_payload: |
      {
        "text": "Test Run #${{ github.run_number }}",
        "attachments": [{
          "color": "${{ job.status == 'success' && '#36a64f' || '#ff0000' }}",
          "fields": [
            { "title": "Status", "value": "${{ job.status }}", "short": true },
            { "title": "Branch", "value": "${{ github.ref_name }}", "short": true },
            { "title": "Report", "value": "<https://YOUR-USERNAME.github.io/test-automation/|View Report>" }
          ]
        }]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Report Types Summary

| Report | Best for | Cost |
|--------|----------|------|
| **Playwright HTML** | Quick local review | Free (built-in) |
| **Allure** | Team dashboards, history, trends | Free (open-source) |
| **GitHub Pages** | Hosting reports publicly | Free |
| **Slack notifications** | Instant team alerts | Free |

---

## Summary

- Playwright HTML report for quick local debugging
- Allure for professional reports with history and trends
- Host on GitHub Pages for free team-accessible dashboards
- Preserve history across runs for trend analysis
- Slack notifications keep the team informed in real-time

---

**Next:** [15.11 Accessibility Testing →](15-11-Accessibility-Testing)
