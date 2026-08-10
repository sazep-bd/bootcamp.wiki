# Professional Skills

> **Read this page before you start coding.** These skills are practiced alongside every section — not learned separately at the end. The earlier you start, the more natural they become.

---

## Why This Matters More Than You Think

Technical skills get you the interview. **Professional skills get you the job — and keep it.**

Companies don't hire developers who can only write code. They hire people who can:
- Explain what they built and why
- Collaborate without friction
- Give and receive feedback gracefully
- Communicate clearly in writing (most work is async/remote)
- Break down complex problems into manageable pieces
- Ask for help effectively (without wasting others' time)

**The reality:** A developer with good communication who writes decent code will always be chosen over a brilliant coder who can't explain their work, writes cryptic PRs, or can't collaborate.

> **Video:** [Soft Skills Every Developer Needs](https://www.youtube.com/watch?v=7wnRbFJPnPE) — Fireship

---

## The Skills and How to Practice Them

### 1. Writing Clear Pull Request Descriptions

Every section's work goes through a PR. Use this as practice for workplace communication.

**Why it matters:** In a team, your PR description is often the only context other developers have before reviewing your code. Bad PRs waste everyone's time.

**The format:**

```markdown
## What
Brief description of what this PR does (1-2 sentences).

## Why
What problem does this solve? What motivated the change?

## How
Key implementation decisions. What approach did you take and why?

## Testing
How did you verify this works? (manual test, unit test, screenshot)

## Screenshots (if UI change)
Before/after, or a demo of the feature working.
```

**Bad PR:** `"fixed stuff"`, `"updates"`, `"WIP"`

**Good PR:** `"feat: add pagination to posts list — users can now navigate between pages of 10 posts. Used cursor-based pagination for performance. Added tests for edge cases (empty page, last page)."`

**Practice:** Every PR you create in this bootcamp — write a proper description. Even though you're solo, write it as if a teammate needs to understand and approve it.

---

### 2. Asking Good Technical Questions

When you're stuck, how you ask for help determines whether you get helped in 5 minutes or ignored.

**Why it matters:** Senior developers and online communities will help you IF your question is clear. Vague questions ("it doesn't work") get ignored or closed.

**The template (use this every time you ask for help):**

```
## What I'm trying to do
[Goal — what you expected to happen]

## What actually happens
[Error message, unexpected behavior, screenshot]

## What I've already tried
[List 2-3 things you attempted]

## Relevant code
[Minimal code snippet that reproduces the issue]

## Environment
[Node version, OS, browser, relevant packages]
```

**Bad question:** "My code doesn't work. Help?"

**Good question:** "I'm trying to fetch posts from my Express API in React (useEffect), but I get a CORS error. I've added `cors()` middleware to Express but the error persists. Here's my Express setup [code] and my React fetch [code]. Running Node 20, Chrome 121. I tried adding `credentials: true` but same result."

**Practice:** When posting on Discord, Stack Overflow, or asking the Gemini tutor — use the template. It forces you to debug first (often solving the problem yourself).

---

### 3. Writing Commit Messages as Communication

Commits tell the story of your project. In a team, people read commit history to understand what changed and why.

**Why it matters:** When a bug appears in production 3 months from now, your team will `git log` to find what changed. Clear messages save hours of investigation.

**You're already using conventional commits (Section 9.4).** Go further:

```bash
# Bad
git commit -m "fix bug"
git commit -m "changes"
git commit -m "asdf"

# Good
git commit -m "fix: prevent duplicate form submission on slow networks"
git commit -m "feat: add dark mode toggle with system preference detection"
git commit -m "refactor: extract auth logic into middleware for reuse across routes"
```

**Practice:** Every commit in this bootcamp — ask yourself "would a stranger understand what I changed and why from this message alone?"

---

### 4. Documenting Your Work (READMEs)

Your README is the first thing anyone sees — employers, collaborators, or future-you.

**Why it matters:** A project with no README looks unfinished. A project with a great README looks professional — even if the code is simple.

**What a good README includes:**

```markdown
# Project Name

One-line description of what this does.

## Demo
[Link to live app or screenshot/GIF]

## Features
- Feature 1
- Feature 2

## Tech Stack
- React, TypeScript, Tailwind
- Express, Prisma, PostgreSQL
- Playwright for E2E testing

## Getting Started

### Prerequisites
- Node.js 20+
- PostgreSQL

### Installation
git clone ...
npm install
cp .env.example .env
npm run dev

## Architecture
[Brief explanation of how the code is organized]

## What I Learned
[Reflection — what was challenging, what clicked]
```

**Practice:** Every section project in this bootcamp — write a README as if showing it to an employer.

---

### 5. Giving and Receiving Code Review Feedback

Code review is how teams maintain quality and share knowledge. It's a two-way communication skill.

**Why it matters:** Being able to review others' code shows senior-level thinking. Receiving feedback gracefully shows you're coachable — the #1 trait managers look for in juniors.

**Giving feedback:**

| Instead of... | Say... |
|---------------|--------|
| "This is wrong" | "Have you considered X? It might handle edge case Y better" |
| "Why did you do this?" (accusatory) | "I'm curious about this approach — what was the reasoning?" |
| "Change this" | "What if we extracted this into a separate function for testability?" |

Always include:
- Something positive ("Nice clean separation here")
- The suggestion with reasoning ("Consider X because Y")
- A question if you're unsure ("Is there a reason for Z?")

**Receiving feedback:**

- Don't take it personally — it's about the code, not you
- Ask clarifying questions if you don't understand
- Thank the reviewer (they spent time helping you improve)
- If you disagree, explain your reasoning calmly — not defensively

**Practice:** If you're doing this bootcamp with others, review each other's PRs. If solo, review your own code after 24 hours — you'll spot issues with fresh eyes.

---

### 6. Writing Daily Progress Updates

In teams, developers post daily updates (stand-ups) to keep everyone aligned.

**Why it matters:** It keeps you accountable, helps others know what you're working on, and surfaces blockers early.

**The format:**

```
Yesterday: [what you completed]
Today: [what you'll work on]
Blockers: [anything stopping you — or "None"]
```

**Example:**

```
Yesterday: Completed Section 5.4 (Prisma setup), added User and Post models, ran first migration.
Today: Starting Section 5.5 (JWT auth) — implementing register and login endpoints.
Blockers: None — environment is working well.
```

**Practice:** Post a daily update as a comment on your current bootcamp issue (in your fork). Even if no one reads it — the habit matters. When you join a team, you'll already know how to communicate progress.

---

### 7. Presenting Your Work (Show & Tell)

Developers regularly demo their work — in sprint reviews, team meetings, or job interviews.

**Why it matters:** If you can't show someone what you built in 2 minutes, they won't understand it. Being able to demo confidently is how you get promoted (and hired).

**How to practice:**

1. Record a 2-minute Loom/screen recording of your project
2. Structure: "Here's what it does [demo] → here's how I built it [quick architecture] → here's what I'd improve next"
3. Add the video link to your README
4. Watch it back — notice filler words, unclear explanations

**For job interviews:**

```
"I built a [what] using [tech]. The main challenge was [X],
which I solved by [approach]. If I had more time, I'd add [improvement]."
```

**Practice:** After each section project, record a 60-second walkthrough. By the end of the bootcamp, you'll have a portfolio of demos AND the confidence to present in interviews.

---

### 8. Breaking Down Work (Estimation)

Professional developers don't start coding immediately. They break work into smaller tasks, estimate effort, and communicate timelines.

**Why it matters:** Managers ask "how long will this take?" If you say "I don't know" or always underestimate, you lose trust. If you can break things down and give realistic estimates, you're immediately more valuable.

**The approach:**

1. Read the requirement
2. Break into subtasks (each should be completable in 1-4 hours)
3. Identify unknowns (things you need to research first)
4. Estimate each subtask
5. Add buffer (multiply by 1.5 for unknowns)

**Example (Section 5.5 — JWT Auth):**

```
- [ ] Research: understand JWT flow (30 min)
- [ ] Install dependencies: bcrypt, jsonwebtoken (15 min)
- [ ] Create auth routes file (15 min)
- [ ] Implement register endpoint (1 hour)
- [ ] Implement login endpoint (1 hour)
- [ ] Create auth middleware (45 min)
- [ ] Test with curl/Thunder Client (30 min)
- [ ] Handle edge cases (duplicate email, wrong password) (45 min)

Estimate: ~5 hours
With buffer (1.5x for learning): ~7-8 hours
```

**Practice:** Before starting each section, break it into subtasks in your issue comment. After completing, compare your estimate vs actual time. You'll get better at this with practice.

---

## How These Skills Show Up in Hiring

| Interview Stage | What They Evaluate |
|-----------------|-------------------|
| Resume screen | Can you write clearly? (README quality, commit history) |
| Phone screen | Can you explain technical concepts verbally? |
| Technical interview | Can you think out loud while problem-solving? |
| Take-home assignment | Can you document, test, and present your work? |
| Team interview / culture fit | Can you collaborate, take feedback, communicate? |
| Reference check | "Was this person good to work with?" |

> **The uncomfortable truth:** Many highly skilled developers don't get hired because they can't communicate. Many average developers get great jobs because they're collaborative, clear, and coachable.

---

## Daily Practice Checklist

Add these habits to your bootcamp workflow:

- [ ] **Join Slack** and post in #bootcamp daily
- [ ] **Every commit:** Write a clear message explaining what and why
- [ ] **Every PR:** Write a proper description (What/Why/How/Testing)
- [ ] **Every day on Slack:** Post a stand-up (Yesterday/Today/Blockers)
- [ ] **Every project:** Write a README with demo, setup, and learnings
- [ ] **When stuck:** Use the question template on Slack (in a thread)
- [ ] **After each section:** Record a 60-second demo video
- [ ] **Before starting:** Break the section into subtasks with time estimates
- [ ] **Help someone:** Reply to a question in #bootcamp at least once a week

These aren't extra work — they're the work. Professional developers do ALL of these daily.

---

## Summary

- Technical skills get interviews; professional skills get jobs
- Communication is mostly **writing** (PRs, messages, docs, commits)
- Start practicing from Section 1 — not "later when you join a team"
- Every PR, commit, and issue comment is an opportunity to practice
- Companies hire coachable communicators over brilliant loners
- Recording demos builds presentation confidence for interviews
- Breaking down work builds estimation skills managers value

---

**Start the bootcamp:** [Section 1.1 Understanding the Terminal →](01-01-Understanding-the-Terminal)
