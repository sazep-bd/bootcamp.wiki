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

Click on `README.md` and add:

```markdown
# Full Stack Developer Bootcamp

My journey from zero to full stack developer.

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
- [ ] Section 12: AI Learning
- [ ] Section 13: Advanced Topics
- [ ] Section 14: Advanced TypeScript

## Start Date

Started: [today's date]
```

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
3. Name: `fullstack-projects` (or `test-automation-framework` for Automation Track)
4. Description: "Full stack web development projects" (or "Test automation framework")
5. **Keep it Public** — this is your portfolio for employers
6. **Do NOT** check "Add a README file" (we already have one)
7. **Do NOT** check "Add .gitignore" (we already have one)
8. Click **"Create repository"**

> **Note:** Choose a name that sounds self-driven. Good: `fullstack-projects`, `web-dev-portfolio`, `test-automation-framework`. Bad: `bootcamp`, `course-work`, `homework`.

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

## Step 9: Verify Your Setup

Let's confirm everything works end to end:

1. Make a change — open `README.md` and check off Section 1:
   ```markdown
   - [x] Section 1: Environment Setup
   ```

2. Stage, commit, and push:
   ```bash
   git add README.md
   git commit -m "docs: complete Section 1 - Environment Setup"
   git push
   ```

3. Check GitHub — the change should appear.

---

## Project Structure Going Forward

As you progress through the bootcamp, your portfolio repo will grow:

```
fullstack-projects/
├── README.md                  (progress tracker)
├── .gitignore
├── section-02-html-css/
│   └── portfolio/
├── section-03-javascript/
│   └── todo-app/
├── section-04-nodejs/
│   └── cli-task-manager/
├── section-05-express/
│   └── blog-api/
├── section-06-react/
│   └── blog-frontend/
├── section-07-nextjs/
│   └── fullstack-app/
└── ...
```

Each section gets its own folder, keeping things organized.

---

## Your Development Workflow

From now on, this is your daily routine:

```
1. Open terminal
2. cd ~/projects/fullstack-projects
3. code .                     (opens VS Code)
4. Work on your code
5. git add .                  (stage changes)
6. git commit -m "message"   (save snapshot)
7. git push                  (upload to GitHub)
```

When you finish a section:
```
8. Go to your bootcamp fork → Issues tab
9. Comment with evidence (link to code in your portfolio repo, screenshot)
10. Close the issue → follow the "Next" link
```

Commit often! A good rule: commit whenever you complete a small, working piece.

---

## Tips for Success

1. **Commit often** — Small, frequent commits are better than big, rare ones
2. **Write clear commit messages** — Future you will thank you
3. **Push daily** — Your code is backed up on GitHub
4. **Don't be afraid to break things** — Git lets you undo anything
5. **Use the terminal** — It gets easier with practice
6. **Check off progress** — Update the README checkboxes as you complete sections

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

If any of these don't work, go back to the relevant page and troubleshoot before moving on.

---

## What's Next?

You now have a complete development environment and your own portfolio repo. In Section 2, you'll start building things — beginning with HTML and CSS to create web pages.

---

**Next:** [2.1 How the Web Works →](02-01-How-the-Web-Works)
