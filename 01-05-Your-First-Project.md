# 1.5 Your First Project

## Putting It All Together

In this page, you'll create your personal portfolio repository — the one you show employers. This is separate from your bootcamp fork (which tracks progress with issues).

> **Reminder: You have two repos.**
> - `YOUR-USERNAME/bootcamp` (fork) — progress tracking via issues
> - `YOUR-USERNAME/fullstack-projects` (created below) — your code portfolio

---

## Why a Separate Portfolio Repo?

- **No "bootcamp" in the name** — looks self-driven to employers
- **No fork badge** — appears as your own initiative
- **Clean commit history** — only your code, no curriculum files
- **Portfolio-friendly** — this is what goes on your resume and LinkedIn
- **Green contribution squares** — daily commits show up on your GitHub profile

---

## Step 1: Create the Project Folder

Open your terminal and run:

```bash
cd ~
mkdir -p projects/fullstack-projects
cd projects/fullstack-projects
```

This creates a `fullstack-bootcamp` folder in your home directory.

---

## Step 2: Initialize Git

```bash
git init
```

You should see: `Initialized empty Git repository in .../fullstack-bootcamp/.git/`

---

## Step 3: Create Essential Files

```bash
touch README.md
touch .gitignore
```

---

## Step 4: Edit README.md

Open the project in VS Code:

```bash
code .
```

Click on `README.md` and add the template for YOUR track:

**Choose the right template based on your track:**

<details>
<summary><strong>Track 1: Full Stack Developer</strong></summary>

```markdown
# Full Stack Developer Portfolio

My journey to becoming a full stack web developer.

## Progress

- [ ] Section 1: Environment Setup
- [ ] Section 2: HTML & CSS
- [ ] Section 3: JavaScript
- [ ] Section 4: Node.js & npm
- [ ] Section 5: Express.js
- [ ] Section 6: React
- [ ] Section 7: Next.js
- [ ] Section 8: Testing
- [ ] Section 9: Code Quality
- [ ] Section 10: CI/CD
- [ ] Section 11: AWS Hosting
- [ ] Section 12: Advanced Topics
- [ ] Section 13: Advanced TypeScript

## Start Date

Started: [today's date]
```
</details>

<details>
<summary><strong>Track 2: Automation Tester</strong></summary>

```markdown
# Test Automation Portfolio

My journey to becoming an automation test engineer.

## Progress

- [ ] Section 1: Environment Setup
- [ ] Section 3: JavaScript
- [ ] Section 4: Node.js & npm
- [ ] Section 9.5: TypeScript
- [ ] Section 14.1–14.5: Playwright, API Testing, BDD
- [ ] Section 14.6–14.8: Visual, Performance, Test Data
- [ ] Section 14.9–14.11: CI/CD, Reporting, Accessibility
- [ ] Section 14.12: Full Test Suite Project
- [ ] Section 14.13: Mobile App Testing

## Start Date

Started: [today's date]
```
</details>

<details>
<summary><strong>Track 3: AWS Developer</strong></summary>

```markdown
# AWS Cloud Developer Portfolio

My journey to becoming an AWS cloud developer.

## Progress

- [ ] Section 1: Environment Setup
- [ ] Section 3: JavaScript
- [ ] Section 4: Node.js & npm
- [ ] Section 9.5: TypeScript
- [ ] Section 10.4: Docker Basics
- [ ] Section 15.1–15.3: AWS Foundations
- [ ] Section 15.4–15.7: Core Services (Lambda, DynamoDB, S3)
- [ ] Section 15.8–15.9: Event-Driven & Step Functions
- [ ] Section 15.10–15.12: CDK, CI/CD, Observability
- [ ] Section 15.13: Serverless Application Project
- [ ] Section 15.14: CloudFormation, SAM & Alternatives

## Start Date

Started: [today's date]
```
</details>

<details>
<summary><strong>Track 4: React Native Developer</strong></summary>

```markdown
# React Native Developer Portfolio

My journey to building cross-platform mobile apps.

## Progress

- [ ] Section 1: Environment Setup
- [ ] Section 3: JavaScript
- [ ] Section 4: Node.js & npm
- [ ] Section 9.5: TypeScript
- [ ] Section 6.1–6.4: React Basics
- [ ] Section 16.1–16.4: RN Foundations (Components, Navigation, Styling)
- [ ] Section 16.5–16.7: Data, State, Forms
- [ ] Section 16.8–16.10: Device APIs, Animations, Testing
- [ ] Section 16.11–16.13: CI/CD, App Store Publishing
- [ ] Section 16.14: Full Mobile App Project

## Start Date

Started: [today's date]
```
</details>

> **Important:** Match your README title and repo name to your track. Don't use "Full Stack" if you're on the mobile track. Suggested repo names:
>
> | Track | Repo Name Ideas |
> |-------|----------------|
> | Full Stack | `fullstack-projects`, `web-dev-portfolio` |
> | Automation Tester | `test-automation-framework`, `qa-portfolio` |
> | AWS Developer | `aws-cloud-projects`, `serverless-portfolio` |
> | React Native | `mobile-app-projects`, `react-native-portfolio` |

---

## Step 5: Edit .gitignore

Click on `.gitignore` and add:

```
# Dependencies
node_modules/

# Environment variables
.env
.env.local

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/settings.json

# Build output
dist/
build/
.next/

# Logs
*.log
npm-debug.log*
```

---

## Step 6: Make Your First Commit

In the VS Code terminal (`` Ctrl + ` ``):

```bash
git add .
git status
```

You should see both files listed as "new file". Now commit:

```bash
git commit -m "feat: initial bootcamp setup with README and gitignore"
```

---

## Step 7: Create YOUR GitHub Repository

1. Go to https://github.com
2. Click the `+` icon → "New repository"
3. Name: choose based on your track (see table below)
4. Description: match your track
5. **Keep it Public** — this is your portfolio for employers
6. **Do NOT** check "Add a README file" (we already have one)
7. **Do NOT** check "Add .gitignore" (we already have one)
8. Click **"Create repository"**

| Track | Repo Name | Description |
|-------|-----------|-------------|
| Full Stack | `fullstack-projects` | Full stack web development projects |
| Automation Tester | `test-automation-framework` | Test automation with Playwright, Appium, BDD |
| AWS Developer | `aws-cloud-projects` | Serverless and cloud-native applications on AWS |
| React Native | `mobile-app-projects` | Cross-platform mobile apps with React Native |

> **Note:** Choose a name that reflects YOUR track. Don't use "fullstack" if you're building mobile apps. Don't use "bootcamp" or "homework" — these are YOUR projects.

---

## Step 8: Push to GitHub

GitHub will show you commands. Use the SSH ones:

```bash
git remote add origin git@github.com:YOUR-USERNAME/fullstack-projects.git
git branch -M main
git push -u origin main
```

Replace `YOUR-USERNAME` with your actual GitHub username (e.g., `git@github.com:janedoe/fullstack-projects.git`).

Refresh the GitHub page — you should see your files!

---

## Step 9: Protect the Main Branch

In professional teams, you never push directly to `main`. All changes go through branches and Pull Requests. Set this up now — you'll follow this workflow for the entire bootcamp.

### Disable Direct Push to Main

1. Go to your repo on GitHub → **Settings** → **Branches**
2. Click **"Add branch ruleset"** (or "Add rule" for classic protection)
3. Branch name pattern: `main`
4. Enable:
   - ✅ **Require a pull request before merging**
   - ✅ **Require approvals** → set to 0 (you're solo, but the PR workflow is enforced)
   - ✅ **Do not allow bypassing the above settings**
5. Click **Create**

Now pushing directly to `main` is blocked — even for you. All changes must go through a PR.

---

## Step 10: Set Up Husky (Commit Quality from Day 1)

Husky enforces code quality checks before every commit. Set it up now so you build good habits from the start:

```bash
npm init -y
npm install -D husky lint-staged prettier
npx husky init
```

Add to `package.json`:

```json
{
  "scripts": {
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx,json,md,css}": [
      "prettier --write"
    ]
  }
}
```

Set up the pre-commit hook:

```bash
echo "npx lint-staged" > .husky/pre-commit
```

Now every commit automatically formats your code. As you learn ESLint and testing (later sections), you'll add more checks here.

Commit this setup:

```bash
git checkout -b chore/setup-husky
git add .
git commit -m "chore: add Husky + lint-staged for code formatting"
git push -u origin chore/setup-husky
```

Then go to GitHub → you'll see a prompt to create a Pull Request. Create it and merge it.

---

## Step 11: Your Branch-Based Workflow

**This is how you'll work for the ENTIRE bootcamp.** Every piece of work goes on a branch, then gets merged via PR.

### Starting New Work

```bash
# Always start from an up-to-date main
git checkout main
git pull

# Create a branch for your work
git checkout -b section-02/portfolio-page
```

### While Working

```bash
# Stage and commit frequently
git add .
git commit -m "feat: add hero section to portfolio"

# Push to your branch
git push -u origin section-02/portfolio-page
```

### When Done — Create a Pull Request

1. Go to GitHub → you'll see "Compare & pull request" banner
2. Title: `feat: complete Section 2 portfolio page`
3. Description: brief summary of what you built
4. Click **"Create pull request"**
5. Review your own changes (Files changed tab)
6. Click **"Merge pull request"** → **"Confirm merge"**
7. Delete the branch (GitHub offers a button after merge)

### Back to Local

```bash
git checkout main
git pull
git branch -d section-02/portfolio-page  # Delete local branch
```

### Branch Naming Convention

```
section-XX/feature-name

Examples:
  section-02/portfolio-page
  section-03/todo-app
  section-05/blog-api-auth
  fix/login-bug
  chore/update-deps
```

---

## Your Development Workflow (Complete)

```
1. git checkout main && git pull           (start fresh)
2. git checkout -b section-XX/feature      (create branch)
3. code .                                  (open VS Code)
4. Work on your code
5. git add . && git commit -m "message"    (commit often)
6. git push -u origin section-XX/feature   (push branch)
7. Create Pull Request on GitHub           (review your work)
8. Merge PR                                (into main)
9. git checkout main && git pull           (back to main)
```

When you finish a section:
```
10. Go to your bootcamp fork → Issues tab
11. Comment with evidence (link to PR or commit)
12. Close the issue → follow the "Next" link
```

> **Why PRs even when working solo?** Every company uses this workflow. You're building muscle memory. Plus, your PR history shows employers you understand professional development practices.

---

## Tips for Success

1. **Always use branches** — never commit directly to main
2. **Commit often** — small, frequent commits are better than big ones
3. **Write clear commit messages** — use conventional format (`feat:`, `fix:`, `docs:`)
4. **One branch per feature/section** — keeps PRs reviewable
5. **Push daily** — your code is backed up on GitHub
6. **Merge via PR** — even solo, this builds the right habit
7. **Delete merged branches** — keep your repo clean

---

## Checklist: Section 1 Complete ✅

Confirm you have:

- [ ] Terminal open and comfortable with basic commands
- [ ] Node.js installed (`node --version` works)
- [ ] npm installed (`npm --version` works)
- [ ] VS Code installed with extensions
- [ ] Git installed and configured
- [ ] GitHub account created
- [ ] SSH key connected
- [ ] Your own repo created and pushed to GitHub
- [ ] Branch protection enabled on `main`
- [ ] Husky + lint-staged set up (via first PR!)
- [ ] Understand the branch → PR → merge workflow

If any of these don't work, go back to the relevant page and troubleshoot before moving on.

---

## What's Next?

You now have a complete development environment and your own portfolio repo. In Section 2, you'll start building things — beginning with HTML and CSS to create web pages.

---

**Next:** [2.1 How the Web Works →](02-01-How-the-Web-Works)
