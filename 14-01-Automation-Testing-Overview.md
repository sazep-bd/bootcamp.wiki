# 14.1 Automation Testing Overview

## Welcome, Manual Tester

You already know *what* to test — test cases, regression suites, exploratory testing, bug reports. This track teaches you *how to automate it* using code.

> **Video:** [Test Automation for Beginners — Full Course](https://www.youtube.com/watch?v=LiGRBqQ5jHc) — freeCodeCamp

> **Video:** [Manual to Automation Tester — Career Roadmap](https://www.youtube.com/watch?v=4LiOYuq7_Gg) — SDET-QA

---

## What is Test Automation?

Instead of manually clicking through a website and checking things with your eyes, you write scripts that do it for you — thousands of times faster, without human error, every single day.

```
Manual Testing:
  You → Open browser → Navigate → Click → Type → Verify → Repeat 😴

Automated Testing:
  Script runs → Browser opens → Navigates → Clicks → Types → Asserts → Reports
  (unattended, parallel, every commit, at 3 AM)
```

---

## The Automation Testing Landscape

| Type | What it tests | Tool (this track) |
|------|--------------|-------------------|
| **E2E / UI** | User workflows in a browser | Playwright |
| **API** | Backend endpoints directly | Playwright API + Axios |
| **Visual Regression** | UI looks correct (pixel-level) | Playwright screenshots |
| **Performance** | Speed and load capacity | k6 |
| **Accessibility** | WCAG compliance | axe-core |
| **BDD** | Business requirements in plain English | Cucumber + Playwright |

---

## Why Node.js + Playwright?

| Tool | Why it won |
|------|-----------|
| **Playwright** | Fastest, most reliable browser automation. Supports Chrome, Firefox, Safari. Built by Microsoft. Replaced Selenium in most modern teams. |
| **Node.js** | Same language (JavaScript/TypeScript) for all test types. Massive ecosystem. |
| **TypeScript** | Auto-complete, catch errors before running. Industry standard for test code. |
| **GitHub Actions** | Free CI/CD. Runs your tests on every commit. |

### What about Selenium / Cypress?

| Tool | Status |
|------|--------|
| **Selenium** | Legacy. Slow, flaky, verbose. Still in old codebases but not for new projects. |
| **Cypress** | Good but limited (no multi-tab, no Safari, slower). Playwright is the successor. |
| **Playwright** | Industry standard for new projects (2023+). Faster, more reliable, full browser coverage. |

---

## What You'll Build in This Track

By the end, you'll have a complete automation framework:

```
test-automation/
├── tests/
│   ├── e2e/                 (UI tests with Page Objects)
│   ├── api/                 (API tests)
│   ├── visual/              (Screenshot comparisons)
│   └── performance/         (k6 load tests)
├── features/                (BDD Gherkin scenarios)
├── step-definitions/        (Cucumber step implementations)
├── pages/                   (Page Object classes)
├── fixtures/                (Test data factories)
├── reports/                 (Generated HTML reports)
├── .github/workflows/       (CI/CD pipeline)
├── playwright.config.ts
├── cucumber.js
└── package.json
```

---

## Career Path: SDET / QA Automation Engineer

| Level | Role | Salary Range (US) |
|-------|------|-------------------|
| Entry | QA Automation Engineer | $70-90k |
| Mid | Senior Automation Engineer | $100-130k |
| Senior | SDET (Software Dev Engineer in Test) | $130-170k |
| Lead | QA Architect / Engineering Manager | $150-200k+ |

Skills that get you hired:
- Playwright / Cypress (browser automation)
- API testing (REST, GraphQL)
- CI/CD pipeline management
- Test reporting and metrics
- Performance testing basics
- TypeScript proficiency

---

## Prerequisites Check

Before starting Section 15, you MUST have completed:

- [x] **Section 1** (all of it): Terminal, Node.js, VS Code, Git installed and working
- [x] **Section 3** (3.1–3.6): JavaScript — variables, functions, arrays, objects, async/await
- [x] **Section 4** (4.1–4.3): Node.js modules, npm, and environment variables
- [x] **Section 9.5**: TypeScript basics — types, interfaces (Playwright uses TypeScript)

**How to verify you're ready:**

```bash
node --version    # Should show v18+ or v20+
npm --version     # Should show a version number
git --version     # Should show a version number
code --version    # VS Code should open
```

You should also be comfortable writing JavaScript/TypeScript: declaring variables, writing functions, using `async/await`, and running files with `node` or `tsx`.

If you haven't done these yet, go back to [Section 1.1](01-01-Understanding-the-Terminal) and work through Sections 1, 3, 4, and 9.5 first. It takes about 3-4 weeks part-time.

---

## Summary

- Automation replaces repetitive manual clicking with reliable scripts
- Playwright is the industry standard for new test automation projects
- This track covers E2E, API, visual, performance, BDD, CI/CD, and reporting
- You'll build a complete, production-ready test framework
- The career path is lucrative and in high demand

---

**Next:** [15.2 Playwright Fundamentals →](14-02-Playwright-Fundamentals)
