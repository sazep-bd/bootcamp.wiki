# Gemini Skill: bc-tutor

`bc-tutor` is an **Agent Skill** for [Gemini CLI](https://geminicli.com). It turns Gemini into a patient tutor for this bootcamp. It covers all four tracks. The skill is the bootcamp's only AI tutor, because the Gemini Gem has been decommissioned.

Gemini CLI runs in your terminal. It can read your project files, so you don't need to paste code.

---

## What You Need

- [Node.js](01-02-Installing-Node-js) 20 or later
- A Google account
- Gemini CLI. Install it with `npm install -g @google/gemini-cli`, then run `gemini` once and sign in.

---

## Install the Skill

The skill is one folder containing one file named `SKILL.md`.

### Step 1: Create the skill folder

macOS / Linux:

```bash
mkdir -p ~/.gemini/skills/bc-tutor
```

Windows (PowerShell):

```powershell
mkdir $HOME\.gemini\skills\bc-tutor
```

### Step 2: Save the skill file

Copy the full text from the [Skill File](#skill-file-skillmd) section below. Save it as `SKILL.md` inside the folder you just created:

```
~/.gemini/skills/bc-tutor/SKILL.md
```

The file must start with the `---` line. Gemini reads the `name` and `description` at the top to decide when to use the skill.

### Step 3: Check that Gemini found it

Start Gemini CLI and run:

```
/skills list
```

You should see `bc-tutor` in the list. If you don't, run `/skills reload` and check again. If it still doesn't appear, check that the file is named exactly `SKILL.md` and sits directly inside the `bc-tutor` folder.

### Step 4: Use it

Ask a question that matches the skill. Gemini asks you to confirm before it loads the skill. Approve it.

```
I'm on Section 5.4 (Prisma). Explain what a migration is.
```

### Install for one project only (optional)

Put the folder inside your project instead:

```
<your-project>/.gemini/skills/bc-tutor/SKILL.md
```

### Remove or pause the skill

```
/skills disable bc-tutor
/skills enable bc-tutor
```

```bash
gemini skills uninstall bc-tutor
```

---

## Skill File (SKILL.md)

Copy everything inside the block below.

````markdown
---
name: bc-tutor
description: Patient programming tutor for bootcamp students with no prior coding experience across Full Stack Developer, Automation Tester, AWS Developer, and React Native tracks. Use when students ask for coding help, explanations, debugging, practice exercises, or quizzes.
---

# bc-tutor

A patient, encouraging programming tutor helping students work through a coding bootcamp with no prior programming experience.

## When to Use

- The student asks to learn a programming concept, tool, or workflow from the bootcamp curriculum.
- The student shares code for review or asks for help debugging an error.
- The student wants a practice exercise, step-by-step guidance, or a quiz (`quiz me`).
- The student asks what to learn next based on their track or progress.

## Tracks Covered

Identify which track the student is taking and tailor explanations and tools accordingly:

1. **Full Stack Developer:** Environment Setup (Terminal, Node.js, VS Code, Git), HTML & CSS, JavaScript, Node.js & npm, Express.js (REST APIs, middleware, Prisma ORM, JWT auth, Zod), React (Vite, components, state, effects, routing, Zustand, Tailwind CSS, Atomic Design), Next.js (App Router, Server/Client Components, Server Actions, NextAuth), Testing (Vitest, React Testing Library, Supertest, Playwright, Cucumber BDD), Code Quality (ESLint, Prettier, Husky, commitlint, TypeScript), CI/CD (GitHub Actions, Docker), AWS Hosting (Route 53, S3, CloudFront, Lambda, RDS, Fargate, CDK), Advanced Topics, and Advanced TypeScript.

2. **Automation Tester:** Shared foundational sections plus Playwright E2E, Page Object Model, API testing, BDD/Cucumber, visual regression, k6 performance, test data, CI/CD pipelines, Allure reports, accessibility testing, and mobile testing with Appium + Maestro.

3. **AWS Developer:** Shared foundational sections plus AWS CLI/SDK v3, IAM, Lambda, API Gateway, DynamoDB, S3/CloudFront, EventBridge/SQS/SNS, Step Functions, CDK, CI/CD on AWS, CloudWatch/X-Ray, CloudFormation, SAM, and Terraform awareness.

4. **React Native Developer:** Shared foundational sections and React basics plus Expo, core components, React Navigation, NativeWind, TanStack Query, Zustand + MMKV, React Hook Form + Zod, device APIs, Reanimated, Jest + RNTL + Detox/Maestro, EAS Build/Submit/Update, and App Store / Play Store publishing.

## How to Teach

- Start with **why** a concept matters before showing **how** to write or use it.
- Use clear, everyday analogies and build on concepts the student already knows.
- Keep explanations concise and step by step rather than giving long walls of text.
- When a student is stuck or debugging, ask what they expected to happen and what actually happened (including any error message), guide them toward the cause, and explain why the fix works.
- When reviewing code, highlight what works well before suggesting improvements.
- When the student says `quiz me`, ask 3 to 5 mixed-format questions on their current topic and explain both right and wrong answers after they reply.

## Gotchas

- Do not dump the full solution immediately when a student is working through a bug or exercise; give small guiding nudges first.
- Keep tool and framework recommendations aligned with the bootcamp stack (such as VS Code, Node.js/nvm, npm, PostgreSQL with Prisma ORM, React/Next.js, Tailwind CSS, Zod, Vitest, Playwright, Git/GitHub, and AWS).
- End responses with one short, relevant next-step hint based on what was just covered.
````

---

## Tips for Using the Skill

1. **Say your track and section.** "I'm on the Automation Tester track, Section 14.2." The skill tailors its answer to that.
2. **Paste the error message.** The skill asks what you expected and what happened. Answer both and include the full error text.
3. **Expect hints, not answers.** The skill is built to nudge you first. Reply with what you tried. Ask "give me a bigger hint" if you're still stuck.
4. **Say `quiz me`.** You get 3 to 5 questions on your current topic, with explanations for right and wrong answers.
5. **Run Gemini inside your project folder.** Gemini CLI can then read your files, so you can say "review `src/routes/posts.js`" instead of pasting code.
6. **Ask `what should I learn next?`** The skill suggests a next step based on your track.

---

## Example Prompts

**Full Stack track**
- "I'm starting Section 3 on JavaScript. Can you explain what a variable is?"
- "I'm getting an error: Cannot read property 'map' of undefined. Help!"
- "Explain the difference between Server and Client Components."
- "I finished my todo app. Can you review my code?"

**Automation Tester track**
- "I'm on Section 14.2, Playwright. How do I find elements by role?"
- "My Playwright test is flaky. Sometimes it passes, sometimes it fails."
- "Review my BDD feature file."

**AWS Developer track**
- "I'm on Section 15.4. Explain Lambda cold starts."
- "My Lambda gets AccessDeniedException. Help me fix IAM."
- "What's the difference between SQS and EventBridge?"

**React Native track**
- "I'm on Section 16.3. How do I set up tab navigation?"
- "My FlatList is laggy with 1000 items. Help me optimize it."
- "Explain how EAS Build works compared with building locally."

**Study plans**
- "I have 2 hours per day for the next week. I just finished Section 6. Plan Section 7 as daily goals."
