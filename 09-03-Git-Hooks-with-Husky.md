# 9.3 Git Hooks with Husky

## What are Git Hooks?

Git hooks are scripts that run automatically at certain points in the Git workflow — before committing, before pushing, etc. They enforce quality gates.

**Husky** makes Git hooks easy to configure and share with your team.

---

## Setup

```bash
npm install -D husky lint-staged
npx husky init
```

This creates a `.husky/` directory and adds a `prepare` script to package.json.

---

## lint-staged

**lint-staged** runs linters only on files that are being committed (not the whole project — much faster):

**package.json:**

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css}": [
      "prettier --write"
    ]
  }
}
```

---

## Pre-commit Hook

**.husky/pre-commit:**

```bash
npx lint-staged
```

Now every time you run `git commit`:
1. Only staged files are checked
2. ESLint runs and auto-fixes
3. Prettier formats
4. If there are unfixable errors, the commit is blocked

---

## Pre-push Hook (run tests)

**.husky/pre-push:**

```bash
npm run test
```

This ensures tests pass before code is pushed to the remote.

---

## Bypassing Hooks (when needed)

```bash
git commit --no-verify -m "WIP: skip hooks"
git push --no-verify
```

Use sparingly — only for work-in-progress or emergencies.

---

## Summary

- Git hooks automate quality checks at commit/push time
- Husky makes hooks easy to set up and share
- lint-staged runs linters only on changed files (fast)
- Pre-commit: lint + format; Pre-push: run tests
- Bad code never reaches the repository

---

**Next:** [9.4 Commit Conventions →](09-04-Commit-Conventions)
