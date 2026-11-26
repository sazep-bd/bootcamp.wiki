# Bootcamp

Welcome to the **Bootcamp** — guided, project-based programs that take you from zero to job-ready. No prior programming knowledge required.

---

## Choose Your Track

This bootcamp offers four learning tracks. Pick the one that matches your career goal:

| Track | Who It's For | Outcome |
|-------|-------------|---------|
| [Full Stack Developer](#track-1-full-stack-developer) | Anyone wanting to build web applications | Build and deploy complete apps (frontend + backend + cloud) |
| [Automation Tester](#track-2-automation-tester) | Manual testers transitioning to automation | Automate UI, API, and performance testing with industry tools |
| [AWS Developer](#track-3-aws-developer) | Developers wanting to specialize in cloud | Build serverless apps, infrastructure as code, and cloud-native services |
| [React Native Developer](#track-4-react-native-developer) | Developers wanting to build mobile apps | Build cross-platform iOS + Android apps, publish to App Store |

All tracks share **Sections 1, 3, and 4** (environment setup, JavaScript, Node.js) — the foundation is the same.

---

## How This Bootcamp Works

Every section includes:
- Concepts explained in plain language
- Step-by-step instructions
- Hands-on exercises
- Real-world project work
- YouTube video links for complex concepts

> **Tip: Get unstuck faster with the AI tutor.** Use the **`bc-tutor` skill**, a study buddy that knows all four tracks and guides you step by step. [Install it](Gemini-Skill-bc-tutor) once, then invoke it with `/bc-tutor` or simply ask a bootcamp or coding question in [Gemini](https://gemini.google.com){:target="_blank" rel="noopener noreferrer"}. It needs only a free Google account. Any email works, not only Gmail. You can also customise the skill instructions to tailor how it helps you.
>
> How to get the most from it:
> - **Say where you are.** Start with "I'm on the React Native track, Section 16.3."
> - **Paste the full error message.** Then say what you expected to happen and what happened instead.
> - **Try first, then ask.** The tutor gives hints before answers. Reply with what you tried.
> - **Say `quiz me`** after each section to check what stuck.
> - **Ask for a practice exercise** when a topic feels shaky.
> - **Ask `what should I learn next?`** if you're unsure what to do after a section.
> - **Don't copy answers blindly.** Ask it to explain why a fix works. You'll need that in interviews.

---

## Before You Start: Required Reading

> ⚠️ **[Professional Skills](Professional-Skills)** — Read this page BEFORE you write any code.
>
> Technical skills alone won't get you hired. This page covers communication, collaboration, and teamwork practices that you MUST practice from day one:
> - How to write PR descriptions that teams actually read
> - How to ask for help without wasting others' time
> - How to do code reviews (give and receive feedback)
> - How to present your work in interviews
> - How to estimate and break down work
>
> These aren't optional "soft skills" — they are what separate candidates who get hired from those who don't.

---

## Join the Community (Slack)

Remote teams communicate on Slack. Join ours to practice workplace communication from day one:

**[Join Kaudhatara Slack →](https://join.slack.com/t/kaudhatara/shared_invite/zt-46d313nau-D99_Sa9mc8xzXwUY00te1Q)**

Channel: **#bootcamp**

### What to do on Slack

| Practice | How | Why |
|----------|-----|-----|
| **Introduce yourself** | Post in #bootcamp: your name, track, and background | Teams introduce themselves on day one |
| **Daily stand-up** | Post daily: Yesterday / Today / Blockers (1-3 sentences) | This is how remote teams stay aligned |
| **Ask for help** | Use threads, include code/error, say what you tried | Learns you to ask good technical questions |
| **Share wins** | Finished a section? Share a screenshot or link | Teams celebrate progress together |
| **Help others** | See someone stuck? Reply in their thread | Teaching solidifies your own knowledge |
| **Code review requests** | Post your PR link and ask for feedback | Builds the review muscle both ways |

### Slack Etiquette (Professional Norms)

- **Use threads** — don't flood the channel with back-and-forth
- **Don't just say "hi"** — include your question in the same message
- **Format code** — use backticks (\`code\`) or code blocks (\`\`\`code\`\`\`)
- **Be specific** — "my API returns 500 on POST /users with this payload [code]" not "it's broken"
- **Respond in reasonable time** — you're not expected to be instant, but don't ghost for days
- **Say thanks** — when someone helps you, acknowledge it

> **Why this matters:** Most tech companies use Slack (or Teams/Discord). Being comfortable with async communication, threading, and asking clear questions is a job skill — not just a bootcamp requirement.

---

## Getting Started (2 Repos)

You'll use **two repositories** — one for tracking, one for your code:

### Repo 1: Fork This Repo (Progress Tracking)

Fork this repository to get your own copy with the wiki and templates:

1. Click the **Fork** button (top-right of this page)
2. This creates `github.com/YOUR-USERNAME/bootcamp`
3. **Copy the wiki to your fork** (forks don't include wikis automatically):
   - First, enable Wiki on your fork: go to your fork → **Settings** → **Features** → check **Wikis** ✅
   - Then clone and push:
   ```bash
   # Clone the original wiki
   git clone https://github.com/sazep-bd/bootcamp.wiki.git
   cd bootcamp.wiki

   # Push to YOUR fork's wiki
   git remote set-url origin https://github.com/YOUR-USERNAME/bootcamp.wiki.git
   git push
   cd ..
   ```
   Now you have the full curriculum in your fork's Wiki tab.

   > **To get updates later** (when curriculum is updated):
   > ```bash
   > cd bootcamp.wiki
   > git remote add upstream https://github.com/sazep-bd/bootcamp.wiki.git
   > git pull upstream master
   > git push origin master
   > ```
4. **Create your progress-tracking issues** (forks don't copy issues automatically):
   ```bash
   # Clone your fork locally
   git clone git@github.com:YOUR-USERNAME/bootcamp.git
   cd bootcamp

   # Run the issue creation script (requires gh CLI)
   chmod +x templates/scripts/create-issues.sh
   ./templates/scripts/create-issues.sh
   ```
   This creates all section issues on YOUR fork's issue tracker.

   > **Don't have `gh` CLI?** Install it: `brew install gh` (macOS) or see [cli.github.com](https://cli.github.com). Then run `gh auth login`.

5. Go to your fork's **Issues** tab — you'll see the issues for every section
6. Work through them in order, provide evidence, and close them as you go

This fork is your **progress dashboard**. We can see your progress via the fork network.

### Keeping Your Fork Updated

The curriculum gets updated occasionally. Sync your fork to get the latest:

**Option 1: GitHub UI (easiest)**
1. Go to your fork on GitHub
2. You'll see: "This branch is X commits behind sazep-bd:main"
3. Click **"Sync fork"** → **"Update branch"**

**Option 2: Command Line**
```bash
# One-time: add the original repo as "upstream"
git remote add upstream https://github.com/sazep-bd/bootcamp.git

# Whenever you want to sync:
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

**Option 3: Subscribe to updates**
- Watch this repo → Custom → check **Releases** (you'll get an email when content changes)
- Subscribe to [Issue #33](https://github.com/sazep-bd/bootcamp/issues/33) for detailed changelogs

### Repo 2: Create Your Portfolio Repo (Your Code)

In [Section 1.5](01-05-Your-First-Project), you'll create a separate public repo with a name that matches your track:

| Track | Suggested Repo Name |
|-------|-------------------|
| Full Stack Developer | `fullstack-projects` or `web-dev-portfolio` |
| Automation Tester | `test-automation-framework` or `qa-portfolio` |
| AWS Developer | `aws-cloud-projects` or `serverless-portfolio` |
| React Native Developer | `mobile-app-projects` or `react-native-portfolio` |

This is what goes on your resume. It looks self-driven — no "bootcamp" in the name, no fork link visible.

| Repo | Purpose | Who Sees It |
|------|---------|-------------|
| `YOUR-USERNAME/bootcamp` (fork) | Track progress with issues | You + instructors |
| `YOUR-USERNAME/fullstack-projects` (fresh) | Your code portfolio | Employers + recruiters |

---

## Progress Tracking: Issue Sequence

After forking, go to **your fork's Issues tab**. Work through them in order for your track.

### Full Stack Developer Track — Issue Sequence

| # | Issue | What You'll Complete |
|---|-------|---------------------|
| 1 | Section 1: Environment Setup | Terminal, Node.js, VS Code, Git, first push |
| 2 | Section 2: HTML & CSS | Portfolio page (responsive) |
| 3 | Section 3: JavaScript | Interactive Todo App |
| 4 | Section 4: Node.js & npm | CLI Task Manager |
| 5 | Section 5: Express.js API | Blog API with auth |
| 6 | Section 6: React | Blog Frontend connected to API |
| 7 | Section 7: Next.js | Full Stack App |
| 8 | Section 8: Testing | Unit + E2E tests |
| 9 | Section 9: Code Quality | ESLint, Prettier, Husky, TypeScript |
| 10 | Section 10: CI/CD | GitHub Actions pipeline + Docker |
| 11 | Section 11: AWS Hosting | App deployed to AWS (live URL) |
| 12 | Section 12: Gemini Tutor | bc-tutor skill installed |
| 13 | Section 12: Advanced Topics | Architecture, publishing, Tailwind, APIs |
| 14 | Section 13: Advanced TypeScript | Professional TypeScript |

### Automation Tester Track — Issue Sequence

| # | Issue | What You'll Complete |
|---|-------|---------------------|
| 1 | Section 1: Environment Setup | Terminal, Node.js, VS Code, Git, first push |
| 2 | Section 3: JavaScript | Variables, functions, async/await |
| 3 | Section 4: Node.js & npm | Modules, packages, scripts |
| 4 | Section 9.5: TypeScript | Types, interfaces (needed for Playwright) |
| 5 | Section 14.1–15.5: Playwright + API + BDD | E2E, API tests, Cucumber |
| 6 | Section 14.6–15.8: Visual, Perf, Data | Visual regression, k6, test data |
| 7 | Section 14.9–15.11: CI/CD + Reports | Pipeline, Allure, accessibility |
| 8 | Section 14.12: Full Test Suite | Complete framework (your portfolio) |

### AWS Developer Track — Issue Sequence

| # | Issue | What You'll Complete |
|---|-------|---------------------|
| 1 | Section 1: Environment Setup | Terminal, Node.js, VS Code, Git, first push |
| 2 | Section 3: JavaScript | Variables, functions, async/await |
| 3 | Section 4: Node.js & npm | Modules, packages, env vars |
| 4 | Section 9.5: TypeScript | Types, interfaces (CDK uses TypeScript) |
| 5 | Section 10.4: Docker Basics | Containers, Dockerfile |
| 6 | Section 15.1–15.3: AWS Foundations | Account, CLI/SDK, IAM |
| 7 | Section 15.4–15.7: Core Services | Lambda, API Gateway, DynamoDB, S3 |
| 8 | Section 15.8–15.9: Event-Driven | EventBridge, SQS, SNS, Step Functions |
| 9 | Section 15.10–15.12: Infra & Ops | CDK, CI/CD, Observability |
| 10 | Section 15.13: Serverless Project | Complete cloud-native application |

### React Native Developer Track — Issue Sequence

| # | Issue | What You'll Complete |
|---|-------|---------------------|
| 1 | Section 1: Environment Setup | Terminal, Node.js, VS Code, Git, first push |
| 2 | Section 3: JavaScript | Variables, functions, async/await |
| 3 | Section 4: Node.js & npm | Modules, packages, env vars |
| 4 | Section 9.5: TypeScript | Types, interfaces |
| 5 | Section 6.1–6.4: React Basics | Components, state, props (web first) |
| 6 | Section 16.1–16.4: RN Foundations | Setup, components, navigation, styling |
| 7 | Section 16.5–16.7: Data & State | APIs, Zustand, forms |
| 8 | Section 16.8–16.10: Native & Testing | Device APIs, testing, debugging |
| 9 | Section 16.11–16.13: Ship It | CI/CD, App Store, Play Store publishing |
| 10 | Section 16.14: Full App Project | Complete app published to stores |

Each issue has:
- Detailed instructions on what to do
- An evidence checklist (commit links, screenshots, live URLs)
- A link to the next issue in the sequence

---

---

# Track 1: Full Stack Developer

**Goal:** Build and deploy complete web applications — frontend, backend, database, testing, CI/CD, and AWS hosting.

**Prerequisites:** None. Absolute zero programming knowledge.

### Recommended Pace

| Pace | Duration |
|------|----------|
| Full-time (6-8 hrs/day) | ~14-16 weeks |
| Part-time (2-3 hrs/day) | ~28-32 weeks |
| Weekend (4-6 hrs) | ~40-44 weeks |

> **Note:** JavaScript (Section 3) and React (Section 6) are the hardest sections for beginners — budget extra time there.

**Start here:** [1.1 Understanding the Terminal](01-01-Understanding-the-Terminal)

---

### Section 1: Environment Setup
Get your computer ready for development.

| # | Page | What You'll Learn |
|---|------|-------------------|
| 1.1 | [Understanding the Terminal](01-01-Understanding-the-Terminal) | Command line basics, navigating folders |
| 1.2 | [Installing Node.js](01-02-Installing-Node-js) | Install Node.js and understand what it is |
| 1.3 | [Installing VS Code](01-03-Installing-VS-Code) | Set up your code editor with essential extensions |
| 1.4 | [Installing Git](01-04-Installing-Git) | Version control setup and basic commands |
| 1.5 | [Your First Project](01-05-Your-First-Project) | Create a project folder, initialize Git |

---

### Section 2: HTML & CSS Fundamentals

| # | Page | What You'll Learn |
|---|------|-------------------|
| 2.1 | [How the Web Works](02-01-How-the-Web-Works) | Browsers, servers, HTTP basics |
| 2.2 | [HTML Basics](02-02-HTML-Basics) | Tags, structure, semantic elements |
| 2.3 | [CSS Basics](02-03-CSS-Basics) | Selectors, properties, the box model |
| 2.4 | [Responsive Design](02-04-Responsive-Design) | Flexbox, Grid, media queries |
| 2.5 | [Project: Portfolio Page](02-05-Project-Portfolio-Page) | Build a responsive personal portfolio |

---

### Section 3: JavaScript Fundamentals

| # | Page | What You'll Learn |
|---|------|-------------------|
| 3.1 | [Variables and Data Types](03-01-Variables-and-Data-Types) | let, const, strings, numbers, booleans |
| 3.2 | [Control Flow](03-02-Control-Flow) | if/else, loops, switch statements |
| 3.3 | [Functions](03-03-Functions) | Declaring functions, arrow functions, scope |
| 3.4 | [Arrays and Objects](03-04-Arrays-and-Objects) | Data structures, methods, destructuring |
| 3.5 | [DOM Manipulation](03-05-DOM-Manipulation) | Select elements, events, dynamic UI |
| 3.6 | [Async JavaScript](03-06-Async-JavaScript) | Promises, async/await, fetch API |
| 3.7 | [Regular Expressions](03-08-Regular-Expressions) | Pattern matching, validation, extraction |
| 3.8 | [Project: Interactive Todo App](03-07-Project-Interactive-Todo-App) | Build a full CRUD app in vanilla JS |

---

### Section 4: Node.js & npm

| # | Page | What You'll Learn |
|---|------|-------------------|
| 4.1 | [Node.js Basics](04-01-Node-js-Basics) | Modules, file system, process |
| 4.2 | [npm and Package Management](04-02-npm-and-Package-Management) | Install packages, package.json, scripts |
| 4.3 | [Environment Variables](04-03-Environment-Variables) | dotenv, configuration management |
| 4.4 | [Project: CLI Task Manager](04-04-Project-CLI-Task-Manager) | Build a command-line application |

---

### Section 5: Express.js API Development

| # | Page | What You'll Learn |
|---|------|-------------------|
| 5.1 | [Express.js Setup](05-01-Express-js-Setup) | Create a server, routing basics |
| 5.2 | [REST API Design](05-02-REST-API-Design) | HTTP methods, status codes, JSON |
| 5.3 | [Middleware](05-03-Middleware) | Request pipeline, error handling, CORS |
| 5.4 | [Database with Prisma](05-04-Database-with-Prisma) | PostgreSQL, ORM, migrations |
| 5.5 | [Authentication with JWT](05-05-Authentication-with-JWT) | Login, tokens, protected routes |
| 5.6 | [Input Validation with Zod](05-06-Input-Validation-with-Zod) | Schema validation, error messages |
| 5.7 | [Project: Blog API](05-07-Project-Blog-API) | Full CRUD API with auth |

---

### Section 6: React Fundamentals

| # | Page | What You'll Learn |
|---|------|-------------------|
| 6.1 | [React Setup with Vite](06-01-React-Setup-with-Vite) | Create React app, project structure |
| 6.2 | [Components and JSX](06-02-Components-and-JSX) | Function components, props, composition |
| 6.3 | [Atomic Design](06-03-Atomic-Design) | Component hierarchy, design systems |
| 6.4 | [State and Events](06-04-State-and-Events) | useState, event handling, forms |
| 6.5 | [Effects and Data Fetching](06-05-Effects-and-Data-Fetching) | useEffect, API calls, loading states |
| 6.6 | [HTTP Client with Axios](06-06-HTTP-Client-with-Axios) | Axios vs fetch, interceptors |
| 6.7 | [Routing with React Router](06-07-Routing-with-React-Router) | Pages, navigation, URL parameters |
| 6.8 | [State Management with Zustand](06-08-State-Management-with-Zustand) | Global state, stores, actions |
| 6.9 | [Styling with Tailwind CSS](06-09-Styling-with-Tailwind-CSS) | Utility-first CSS, responsive design |
| 6.10 | [Project: Blog Frontend](06-10-Project-Blog-Frontend) | Connect to Blog API, full UI |

---

### Section 7: Next.js Full Stack

| # | Page | What You'll Learn |
|---|------|-------------------|
| 7.1 | [Next.js Setup](07-01-Next-js-Setup) | App Router, project structure |
| 7.2 | [Pages and Layouts](07-02-Pages-and-Layouts) | File-based routing, nested layouts |
| 7.3 | [Server Components](07-03-Server-Components) | Server vs Client components, data fetching |
| 7.4 | [Server Actions](07-04-Server-Actions) | Form handling, mutations, revalidation |
| 7.5 | [API Routes](07-05-API-Routes) | Route handlers, middleware |
| 7.6 | [Authentication with NextAuth](07-06-Authentication-with-NextAuth) | OAuth, sessions, protected pages |
| 7.7 | [Project: Full Stack App](07-07-Project-Full-Stack-App) | Complete Next.js application |

---

### Section 8: Testing

| # | Page | What You'll Learn |
|---|------|-------------------|
| 8.1 | [Testing Fundamentals](08-01-Testing-Fundamentals) | Why test, types of tests, test pyramid |
| 8.2 | [Unit Testing with Vitest](08-02-Unit-Testing-with-Vitest) | Test functions, mocking, coverage |
| 8.3 | [Component Testing](08-03-Component-Testing) | React Testing Library, user events |
| 8.4 | [API Testing with Supertest](08-04-API-Testing-with-Supertest) | Integration tests for Express routes |
| 8.5 | [E2E Testing with Playwright](08-05-E2E-Testing-with-Playwright) | Browser automation, page objects |
| 8.6 | [BDD with Cucumber](08-06-BDD-with-Cucumber) | Gherkin syntax, step definitions |
| 8.7 | [Test Coverage and Reporting](08-07-Test-Coverage-and-Reporting) | Coverage thresholds, CI integration |

---

### Section 9: Code Quality

| # | Page | What You'll Learn |
|---|------|-------------------|
| 9.1 | [ESLint Setup](09-01-ESLint-Setup) | Linting rules, auto-fix, plugins |
| 9.2 | [Prettier Setup](09-02-Prettier-Setup) | Code formatting, editor integration |
| 9.3 | [Git Hooks with Husky](09-03-Git-Hooks-with-Husky) | Pre-commit hooks, lint-staged |
| 9.4 | [Commit Conventions](09-04-Commit-Conventions) | Conventional commits, commitlint |
| 9.5 | [TypeScript Introduction](09-05-TypeScript-Introduction) | Types, interfaces, type safety |

---

### Section 10: CI/CD Pipeline

| # | Page | What You'll Learn |
|---|------|-------------------|
| 10.1 | [GitHub Actions Basics](10-01-GitHub-Actions-Basics) | Workflows, triggers, jobs, secrets |
| 10.2 | [CI Pipeline](10-02-CI-Pipeline) | Lint, test, build on every PR |
| 10.3 | [CD Pipeline](10-03-CD-Pipeline) | Auto-deploy on merge to main |
| 10.4 | [Docker Basics](10-04-Docker-Basics) | Containers, Dockerfile, docker-compose |

---

### Section 11: AWS Hosting

| # | Page | What You'll Learn |
|---|------|-------------------|
| 11.1 | [AWS Account Setup](11-01-AWS-Account-Setup) | Create account, IAM, billing alerts |
| 11.2 | [Domain and DNS with Route 53](11-02-Domain-and-DNS-with-Route-53) | Buy domain, configure DNS records |
| 11.3 | [SSL Certificates with ACM](11-03-SSL-Certificates-with-ACM) | HTTPS setup, certificate management |
| 11.4 | [Static Hosting with S3 + CloudFront](11-04-Static-Hosting-S3-CloudFront) | Deploy frontend, CDN, custom domain |
| 11.5 | [Serverless with Lambda + API Gateway](11-05-Serverless-Lambda-API-Gateway) | Deploy API without servers |
| 11.6 | [Database with RDS](11-06-Database-with-RDS) | Managed PostgreSQL, security groups |
| 11.7 | [Container Hosting with Fargate](11-07-Container-Hosting-with-Fargate) | ECS, task definitions, load balancer |
| 11.8 | [Infrastructure as Code with CDK](11-08-Infrastructure-as-Code-with-CDK) | Define infrastructure in TypeScript |
| 11.9 | [Monitoring and Logging](11-09-Monitoring-and-Logging) | CloudWatch, alarms, log insights |

---

### Section 12: Advanced Topics (Job-Ready)

| # | Page | What You'll Learn |
|---|------|-------------------|
| 12.1 | [Application Architecture](12-01-Application-Architecture) | Layered architecture, services, repositories, DDD |
| 12.2 | [Semantic Versioning](12-02-Semantic-Versioning) | SemVer, version ranges, semantic-release tool |
| 12.3 | [Publishing npm Modules](12-03-Publishing-npm-Modules) | Build, package, and publish to npm registry |
| 12.4 | [Publishing Docker Containers](12-04-Publishing-Docker-Containers) | Push images to Docker Hub, ghcr.io |
| 12.5 | [Advanced Tailwind CSS](12-05-Advanced-Tailwind-CSS) | Custom themes, shadcn/ui, animations, dark mode |
| 12.6 | [Advanced REST API Design](12-06-Advanced-REST-API-Design) | OpenAPI docs, cursor pagination, versioning, caching |
| 12.7 | [Headless CMS and GraphQL](12-07-Headless-CMS-and-GraphQL) | Hygraph, Strapi, GraphQL queries, Next.js integration |
| 12.8 | [Web Security and Debugging](12-08-Web-Security-and-Debugging) | CSP, CORS, cookies, caching, SSL, DNS, MIME errors |
| 12.9 | [Date and Time Handling](12-09-Date-Time-Handling) | Timezones, dayjs, ISO 8601, formatting |
| 12.10 | [Debugging Techniques](12-10-Debugging-Techniques) | VS Code debugger, breakpoints, console methods, DevTools |
| 12.11 | [HTTP Deep Dive](12-11-HTTP-Deep-Dive) | Headers, status codes, caching, content negotiation, curl |
| 12.12 | [Shell Scripting Basics](12-12-Shell-Scripting-Basics) | Bash scripts, automation, CI helpers |
| 12.13 | [Dependency Security](12-13-Dependency-Security) | npm audit, overrides, block PRs, weekly scans, Dependabot |
| 12.14 | [Authentication Tokens and Keys](12-14-Authentication-Tokens-and-Keys) | SSH keys, PATs, deploy keys, OIDC, token security |
| 12.15 | [Reverse Proxy (Nginx and Caddy)](12-15-Reverse-Proxy) | SSL termination, load balancing, Docker Compose, auto-HTTPS |
| 12.16 | [Webhooks](12-16-Webhooks) | Signature verification, HMAC, Stripe/GitHub examples, ngrok |
| 12.17 | [Machine-to-Machine Auth](12-17-Machine-to-Machine-Auth) | HMAC, AWS SigV4, OAuth Client Credentials, mTLS, JWT RS256 |
| 12.18 | [Portfolio Exercises](12-18-Portfolio-Exercises) | Publish npm package, Docker image, live API docs, test dashboard, CLI tool |
| 12.19 | [Resilient APIs](12-19-Resilient-APIs) | Retries with backoff, idempotency keys, stateless design, circuit breaker |
| 12.20 | [JavaScript Polyfills](12-20-JavaScript-Polyfills) | Write map/filter/reduce/Promise/bind from scratch, core-js, Babel, interview prep |

---

### Section 13: Advanced TypeScript

| # | Page | What You'll Learn |
|---|------|-------------------|
| 13.1 | [TypeScript Project Setup](13-01-TypeScript-Project-Setup) | Strict config, tsx, production builds |
| 13.2 | [Advanced Types](13-02-Advanced-Types) | Unions, discriminated unions, utility types, narrowing |
| 13.3 | [Generics Deep Dive](13-03-Generics-Deep-Dive) | Constraints, keyof, mapped types, conditional types |
| 13.4 | [TypeScript with React](13-04-TypeScript-with-React) | Typed props, hooks, events, generic components |
| 13.5 | [TypeScript with Express](13-05-TypeScript-with-Express) | Typed routes, middleware, Zod inference |
| 13.6 | [TypeScript Patterns](13-06-TypeScript-Patterns) | Branding, exhaustive switch, Result type, best practices |

---

---

# Track 2: Automation Tester

**Goal:** Transition from manual testing to automated testing using industry-standard tools on the Node.js platform.

**For:** Experienced manual testers who know testing concepts (test cases, bug reports, test plans) but have zero coding/automation experience.

**What you'll be able to do after this track:**
- Write and maintain E2E test suites with Playwright
- Automate API testing with real assertions
- Implement BDD with Cucumber (Gherkin)
- Run visual regression testing
- Build CI/CD pipelines that run tests automatically
- Generate and host professional test reports
- Performance test with k6
- Manage test data and environments

### Recommended Pace

| Pace | Duration |
|------|----------|
| Full-time (6-8 hrs/day) | ~10-12 weeks |
| Part-time (2-3 hrs/day) | ~20-24 weeks |
| Weekend (4-6 hrs) | ~30-34 weeks |

### Shared Foundations (from Track 1)

Complete these first in order — they set up your computer and teach you the language your tests are written in:

| Step | Section | Pages | What You'll Set Up |
|------|---------|-------|-------------------|
| 1 | [Environment Setup](01-01-Understanding-the-Terminal) | 1.1–1.5 | Terminal, Node.js, VS Code, Git, your GitHub repo |
| 2 | [JavaScript Fundamentals](03-01-Variables-and-Data-Types) | 3.1–3.6 | Variables, functions, async/await (the language your tests use) |
| 3 | [Node.js & npm](04-01-Node-js-Basics) | 4.1–4.3 | Running scripts, installing packages, environment variables |
| 4 | [TypeScript Introduction](09-05-TypeScript-Introduction) | 9.5 | Types, interfaces — Playwright tests are written in TypeScript |

> **Do not skip these.** You cannot write automation without Node.js installed, VS Code configured, and JavaScript understood. Section 1 takes 2-3 days. Section 3 takes 1-2 weeks. Section 4 takes 2-3 days. Section 9.5 takes 1 day.

> **Section 2 (HTML/CSS) is optional** — skim [2.1 How the Web Works](02-01-How-the-Web-Works) for context on HTTP, but you don't need to build websites.

**After completing Sections 1, 3, 4, and 9.5, start here:**

---

### Section 14: Automation Testing Track

| # | Page | What You'll Learn |
|---|------|-------------------|
| 14.1 | [Automation Testing Overview](14-01-Automation-Testing-Overview) | Test automation landscape, career path, tools map |
| 14.2 | [Playwright Fundamentals](14-02-Playwright-Fundamentals) | Setup, selectors, actions, assertions, first test |
| 14.3 | [Playwright Advanced](14-03-Playwright-Advanced) | Page Object Model, fixtures, parallelization, multi-browser |
| 14.4 | [API Testing with Playwright](14-04-API-Testing-with-Playwright) | Request context, REST assertions, auth flows |
| 14.5 | [BDD with Cucumber + Playwright](14-05-BDD-Cucumber-Playwright) | Gherkin features, step definitions, living documentation |
| 14.6 | [Visual Regression Testing](14-06-Visual-Regression-Testing) | Screenshot comparison, pixel diffing, baseline management |
| 14.7 | [Performance Testing with k6](14-07-Performance-Testing-k6) | Load tests, stress tests, thresholds, reporting |
| 14.8 | [Test Data Management](14-08-Test-Data-Management) | Factories, fixtures, database seeding, cleanup strategies |
| 14.9 | [CI/CD for Test Automation](14-09-CICD-for-Test-Automation) | GitHub Actions, scheduled runs, parallel execution, artifacts |
| 14.10 | [Test Reporting and Dashboards](14-10-Test-Reporting-Dashboards) | Allure, HTML reports, GitHub Pages hosting, Slack notifications |
| 14.11 | [Accessibility Testing](14-11-Accessibility-Testing) | axe-core, WCAG compliance scanning, CI integration |
| 14.12 | [Project: Full Test Suite](14-12-Project-Full-Test-Suite) | Complete automation framework for a real web app |
| 14.13 | [Mobile App Testing](14-13-Mobile-App-Testing) | Appium, Maestro, device farms, mobile CI pipelines |

---

---

# Track 3: AWS Developer

**Goal:** Build cloud-native applications and infrastructure on AWS using the Node.js/TypeScript ecosystem.

**For:** Developers who want to specialize in AWS — serverless, infrastructure as code, event-driven architectures, and cloud services. High demand, high pay.

**What you'll be able to do after this track:**
- Build serverless APIs with Lambda + API Gateway
- Define infrastructure with AWS CDK (TypeScript)
- Design event-driven systems with EventBridge + SQS + SNS
- Use DynamoDB for high-scale NoSQL workloads
- Orchestrate workflows with Step Functions
- Containerize and deploy with ECS/Fargate
- Implement CI/CD with GitHub Actions + AWS
- Monitor and troubleshoot with CloudWatch and X-Ray
- Prepare for the AWS Developer Associate certification

### Recommended Pace

| Pace | Duration |
|------|----------|
| Full-time (6-8 hrs/day) | ~10-12 weeks |
| Part-time (2-3 hrs/day) | ~20-24 weeks |
| Weekend (4-6 hrs) | ~30-34 weeks |

### Shared Foundations (from Track 1)

Complete these first in order:

| Step | Section | Pages | What You'll Set Up |
|------|---------|-------|-------------------|
| 1 | [Environment Setup](01-01-Understanding-the-Terminal) | 1.1–1.5 | Terminal, Node.js, VS Code, Git, your GitHub repo |
| 2 | [JavaScript Fundamentals](03-01-Variables-and-Data-Types) | 3.1–3.6 | Variables, functions, async/await |
| 3 | [Node.js & npm](04-01-Node-js-Basics) | 4.1–4.3 | Modules, packages, environment variables |
| 4 | [TypeScript Introduction](09-05-TypeScript-Introduction) | 9.5 | Types, interfaces (CDK is written in TypeScript) |
| 5 | [Docker Basics](10-04-Docker-Basics) | 10.4 | Containers, Dockerfile (needed for Fargate) |

> **Do not skip these.** AWS CDK is TypeScript, Lambda functions are Node.js, and containers require Docker basics. Section 1 takes 2-3 days. Section 3 takes 1-2 weeks. Section 4 takes 3 days. Section 9.5 takes 1 day. Section 10.4 takes 1 day.

> **Section 11 (AWS Hosting from Track 1) is optional.** It covers the same services at a basic level. Track 3 goes much deeper — you can skip Section 11 entirely.

**After completing Sections 1, 3, 4, 9.5, and 10.4, start here:**

---

### Section 15: AWS Developer Track

| # | Page | What You'll Learn |
|---|------|-------------------|
| 15.1 | [AWS Developer Overview](15-01-AWS-Developer-Overview) | Career path, certifications, services landscape, account setup |
| 15.2 | [AWS CLI and SDK](15-02-AWS-CLI-and-SDK) | CLI commands, AWS SDK for JavaScript, credentials, profiles |
| 15.3 | [IAM Deep Dive](15-03-IAM-Deep-Dive) | Policies, roles, least privilege, cross-service permissions |
| 15.4 | [Lambda Deep Dive](15-04-Lambda-Deep-Dive) | Handlers, layers, cold starts, environment, versioning, aliases |
| 15.5 | [API Gateway](15-05-API-Gateway) | REST vs HTTP APIs, stages, authorizers, request validation |
| 15.6 | [DynamoDB](15-06-DynamoDB) | Table design, partition keys, GSIs, queries, single-table design |
| 15.7 | [S3 and CloudFront](15-07-S3-and-CloudFront) | Buckets, presigned URLs, lifecycle policies, CDN distribution |
| 15.8 | [Event-Driven Architecture](15-08-Event-Driven-Architecture) | EventBridge, SQS, SNS, decoupled systems, fan-out patterns |
| 15.9 | [Step Functions](15-09-Step-Functions) | State machines, workflow orchestration, error handling, retries |
| 15.10 | [Infrastructure as Code with CDK](15-10-CDK-Deep-Dive) | Constructs, stacks, environments, testing, best practices |
| 15.11 | [CI/CD on AWS](15-11-CICD-on-AWS) | GitHub Actions + AWS, CodePipeline, blue-green deployments |
| 15.12 | [Observability](15-12-Observability) | CloudWatch Logs/Metrics, X-Ray tracing, alarms, dashboards |
| 15.13 | [Project: Serverless Application](15-13-Project-Serverless-App) | Complete event-driven app with CDK, Lambda, DynamoDB, API GW |
| 15.14 | [CloudFormation, SAM, and Alternatives](15-14-CloudFormation-SAM-and-Alternatives) | CloudFormation, SAM, Terraform, Serverless Framework, SST |

---

---

# Track 4: React Native Developer

**Goal:** Build cross-platform mobile apps (iOS + Android) with a single JavaScript/TypeScript codebase and publish to the App Store and Google Play.

**For:** Developers who want to build mobile apps without learning Swift/Kotlin separately. React knowledge helps but isn't required — the shared foundations cover it.

**What you'll be able to do after this track:**
- Build native iOS and Android apps with React Native + Expo
- Implement navigation, gestures, and animations
- Access device APIs (camera, location, notifications, storage)
- Style with NativeWind (Tailwind for React Native)
- Manage state with Zustand and React Query
- Test with Jest, React Native Testing Library, and Detox (E2E)
- Build and deploy with EAS (Expo Application Services)
- Publish to Apple App Store and Google Play Store
- Set up OTA (Over-the-Air) updates

### Recommended Pace

| Pace | Duration |
|------|----------|
| Full-time (6-8 hrs/day) | ~10-12 weeks |
| Part-time (2-3 hrs/day) | ~20-24 weeks |
| Weekend (4-6 hrs) | ~30-34 weeks |

### Shared Foundations

Complete these first in order:

| Step | Section | Pages | What You'll Set Up |
|------|---------|-------|-------------------|
| 1 | [Environment Setup](01-01-Understanding-the-Terminal) | 1.1–1.5 | Terminal, Node.js, VS Code, Git, your GitHub repo |
| 2 | [JavaScript Fundamentals](03-01-Variables-and-Data-Types) | 3.1–3.8 | Variables, functions, async/await, regex |
| 3 | [Node.js & npm](04-01-Node-js-Basics) | 4.1–4.3 | Running scripts, installing packages, environment variables |
| 4 | [TypeScript Introduction](09-05-TypeScript-Introduction) | 9.5 | Types, interfaces (React Native uses TypeScript) |
| 5 | [React Basics](06-01-React-Setup-with-Vite) | 6.1–6.4 | Components, JSX, state, effects (same patterns in RN) |

> **Do not skip React basics (6.1–6.4).** React Native uses the exact same component model, hooks, and patterns as React web. Learning them on web first (with instant browser feedback) is much easier than starting on mobile.

**After completing Sections 1, 3, 4, 9.5, and 6.1–6.4, start here:**

---

### Section 16: React Native Developer Track

| # | Page | What You'll Learn |
|---|------|-------------------|
| 16.1 | [React Native Overview](16-01-React-Native-Overview) | RN ecosystem, Expo vs bare, career path, setup |
| 16.2 | [Core Components](16-02-Core-Components) | View, Text, Image, ScrollView, FlatList, Pressable |
| 16.3 | [Navigation](16-03-Navigation) | React Navigation, stacks, tabs, drawers, deep linking |
| 16.4 | [Styling and Layout](16-04-Styling-and-Layout) | StyleSheet, Flexbox, NativeWind (Tailwind), responsive design |
| 16.5 | [Data Fetching and APIs](16-05-Data-Fetching-APIs) | React Query (TanStack), Axios, offline support |
| 16.6 | [State Management](16-06-State-Management-RN) | Zustand, AsyncStorage, MMKV, persisted state |
| 16.7 | [Forms and Validation](16-07-Forms-and-Validation-RN) | React Hook Form, Zod, keyboard handling |
| 16.8 | [Native Device APIs](16-08-Native-Device-APIs) | Camera, location, notifications, biometrics, file system |
| 16.9 | [Animations and Gestures](16-09-Animations-and-Gestures) | Reanimated, Gesture Handler, Lottie |
| 16.10 | [Testing React Native](16-10-Testing-React-Native) | Jest, RNTL, Detox E2E, Maestro |
| 16.11 | [Debugging and Performance](16-11-Debugging-and-Performance) | Flipper, Reactotron, profiling, Hermes |
| 16.12 | [CI/CD with EAS](16-12-CICD-with-EAS) | EAS Build, EAS Submit, OTA updates, GitHub Actions |
| 16.13 | [Publishing to App Stores](16-13-Publishing-to-App-Stores) | Apple App Store, Google Play, certificates, review process |
| 16.14 | [Project: Full Mobile App](16-14-Project-Full-Mobile-App) | Complete app built, tested, and published |
| 16.15 | [Mobile CI/CD Alternatives](16-15-Mobile-CICD-Alternatives) | Fastlane, Bitrise, Codemagic, GitHub Actions, Firebase |

---

## Prerequisites

- A computer (Windows, macOS, or Linux)
- Internet connection
- Curiosity and willingness to learn

**Track 1:** No prior programming experience needed.
**Track 2:** Manual testing experience assumed (you know what test cases, regression testing, and bug reports are).
**Track 3:** Basic programming understanding helpful but not required (the shared foundations cover it).
**Track 4:** No prior mobile development experience needed (React basics are covered in shared foundations).

---

## [Official References](Official-References)

Every tool, framework, and standard in this bootcamp with links to official documentation.

## [Gemini AI Tutor Skill](Gemini-Skill-bc-tutor)
Install the bc-tutor skill in Gemini CLI. It's a study buddy that knows all four tracks.

## [Industry Certifications](Certifications)

Recommended certifications for each track with study resources.

---

## Start Here

1. **Fork this repo** (click the Fork button at the top of this page)
2. Go to your fork's **Issues** tab — find Issue #14 "Section 1: Environment Setup"
3. Start reading [1.1 Understanding the Terminal](01-01-Understanding-the-Terminal)
4. When done, provide evidence on the issue and close it
5. Follow the "Next" link to your next issue

**Full Stack Track** starts at: Issue #14 → Section 1
**Automation Tester Track** starts at: Issue #14 → Section 1 (then skip to Section 3)
**AWS Developer Track** starts at: Issue #14 → Section 1 (then Sections 3, 4, 9.5, 10.4, then Section 15)
**React Native Track** starts at: Issue #14 → Section 1 (then Sections 3, 4, 9.5, 6.1–6.4, then Section 16)
