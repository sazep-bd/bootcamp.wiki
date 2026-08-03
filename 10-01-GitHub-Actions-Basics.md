# 10.1 GitHub Actions Basics

## What is CI/CD?

**CI** (Continuous Integration) — Automatically build and test code on every push/PR.
**CD** (Continuous Deployment) — Automatically deploy code that passes CI.

Together they ensure that only tested, working code reaches production.

> **Video:** [CI/CD In 5 Minutes](https://www.youtube.com/watch?v=42UP1fxi2SY) — Fireship

> **Video:** [GitHub Actions Tutorial — Full Course](https://www.youtube.com/watch?v=R8_veQiYBjI) — freeCodeCamp

---

## What is GitHub Actions?

GitHub Actions is GitHub's built-in CI/CD system. It runs workflows (scripts) triggered by events in your repository.

---

## Core Concepts

| Concept | What it is |
|---------|-----------|
| **Workflow** | A YAML file that defines automation |
| **Event/Trigger** | What starts the workflow (push, PR, schedule) |
| **Job** | A set of steps that run on a machine |
| **Step** | A single task (run a command, use an action) |
| **Action** | A reusable step (e.g., `actions/checkout`) |
| **Runner** | The machine that executes jobs |

---

## Your First Workflow

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

Push this to GitHub and the workflow runs automatically on every push and PR.

---

## Triggers

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 0 * * 1" # Every Monday at midnight
  workflow_dispatch: # Manual trigger button
```

---

## Environment Variables and Secrets

### Plain Environment Variables

Non-sensitive values can be set directly in the workflow:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      NODE_ENV: production
      API_URL: https://api.myapp.com

    steps:
      - name: Deploy
        run: echo "Deploying to $API_URL"
```

### Secrets (Sensitive Values)

Secrets are encrypted values that never appear in logs. Use them for tokens, passwords, and API keys.

```yaml
steps:
  - name: Deploy
    run: echo "Deploying..."
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## How to Add Secrets to GitHub

### Step-by-Step: Repository Secrets

1. Go to your repository on GitHub
2. Click **Settings** (tab at the top)
3. In the left sidebar, click **Secrets and variables** → **Actions**
4. Click **New repository secret**
5. Enter the **Name** (e.g., `NPM_TOKEN`) — this is what you use in `${{ secrets.NPM_TOKEN }}`
6. Enter the **Secret value** (the actual token/password)
7. Click **Add secret**

Repeat for each secret your workflow needs.

> **Note:** Secret names are case-insensitive but conventionally UPPER_SNAKE_CASE. The value is encrypted — once saved, you can never view it again (only update or delete).

### Common Secrets You'll Need

| Secret Name | Where to Get It | Used For |
|-------------|----------------|----------|
| `NPM_TOKEN` | npmjs.com → Access Tokens → Generate (type: Automation) | Publishing npm packages |
| `DOCKERHUB_USERNAME` | Your Docker Hub username | Pushing Docker images |
| `DOCKERHUB_TOKEN` | Docker Hub → Account Settings → Security → New Access Token | Pushing Docker images |
| `AWS_ACCESS_KEY_ID` | AWS IAM → Users → Security credentials → Create access key | AWS deployments |
| `AWS_SECRET_ACCESS_KEY` | (Provided when you create the access key above) | AWS deployments |
| `DATABASE_URL` | Your database connection string | Migrations, seeding |
| `VERCEL_TOKEN` | Vercel → Settings → Tokens | Vercel deployments |

### Organization Secrets (Shared Across Repos)

If you have multiple repos that need the same secret:

1. Go to your GitHub **Organization** settings
2. Secrets and variables → Actions → New organization secret
3. Choose which repos can access it

### Environment Secrets (Per-Environment)

For staging vs production with different values:

1. Repository → Settings → Environments → New environment
2. Name it `production` (or `staging`)
3. Add secrets specific to that environment
4. In your workflow:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # ← Uses production-specific secrets
    steps:
      - run: echo "Deploying with production DATABASE_URL"
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### The GITHUB_TOKEN (Automatic)

`GITHUB_TOKEN` is special — it's **automatically provided** by GitHub. You never need to create it:

```yaml
env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

It has permissions to:
- Push to the current repo
- Create releases
- Comment on PRs
- Push to ghcr.io (GitHub Container Registry)

Configure its permissions at the top of your workflow:

```yaml
permissions:
  contents: write    # Push commits, create releases
  packages: write    # Push to ghcr.io
  pull-requests: write  # Comment on PRs
```

---

## Security Rules for Secrets

1. **Never echo secrets** — GitHub masks them in logs, but don't test this
2. **Never commit secrets** — use `.env` locally, secrets in CI
3. **Rotate regularly** — especially after someone leaves the team
4. **Minimum permissions** — npm tokens should be "Automation" (not "Publish")
5. **Pull requests from forks** don't have access to secrets (security protection)

---

## Caching Dependencies

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: "npm" # Caches node_modules based on package-lock.json
```

This makes subsequent runs much faster.

---

## Matrix Strategy (test on multiple versions)

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
```

---

## Viewing Results

- Go to your repository → "Actions" tab
- See each workflow run with pass/fail status
- Click a run to see detailed logs per step
- PRs show check status (green checkmark or red X)

---

## Summary

- GitHub Actions runs workflows on repository events
- Workflows are YAML files in `.github/workflows/`
- Jobs run on virtual machines (ubuntu-latest)
- Steps execute commands or reuse pre-built actions
- Secrets store sensitive values safely
- Every PR gets automatic checks before merging

---

**Next:** [10.2 CI Pipeline →](10-02-CI-Pipeline)
