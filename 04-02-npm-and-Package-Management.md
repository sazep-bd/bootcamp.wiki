# 4.2 npm and Package Management

## What is npm?

**npm** (Node Package Manager) is a tool that:
1. Downloads and installs code packages (libraries) other developers have published
2. Manages your project's dependencies
3. Runs scripts (build, test, start, etc.)

It's like an app store for JavaScript code. There are over 2 million packages available.

> **Video:** [NPM Crash Course](https://www.youtube.com/watch?v=jHDhaSSKmB0) — Traversy Media

> **Video:** [package.json — An Explanation for the Rest of Us](https://www.youtube.com/watch?v=P3aKRdUyr0s) — Fireship

---

## package.json

Every Node.js project has a `package.json` file — it's the project's "identity card":

```bash
npm init -y
```

This creates:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "type": "module",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "Your Name",
  "license": "MIT"
}
```

### Key Fields

| Field | Purpose |
|-------|---------|
| `name` | Project name (lowercase, no spaces) |
| `version` | Semantic version (major.minor.patch) |
| `type` | `"module"` for ES modules |
| `scripts` | Commands you can run with `npm run` |
| `dependencies` | Packages needed in production |
| `devDependencies` | Packages only needed during development |

---

## Installing Packages

### Install a Dependency (needed in production)

```bash
npm install axios
npm install dayjs
```

Shorthand: `npm i axios`

### Install a Dev Dependency (only needed during development)

```bash
npm install --save-dev vitest
npm install -D eslint prettier
```

### What Happens When You Install?

1. Package is downloaded to `node_modules/` folder
2. `package.json` gets updated with the package name + version
3. `package-lock.json` is created/updated (locks exact versions)

### Install All Dependencies (from existing project)

When you clone a project:

```bash
npm install
```

This reads `package.json` and installs everything listed.

---

## node_modules and .gitignore

`node_modules/` can be **huge** (hundreds of MB). Never commit it to Git:

```
# .gitignore
node_modules/
```

When someone clones your project, they run `npm install` to recreate it.

---

## package-lock.json

This file locks the exact version of every package (and their sub-dependencies). **Always commit this file** — it ensures everyone gets identical installations.

---

## Semantic Versioning (SemVer)

Versions follow: `MAJOR.MINOR.PATCH`

> **Note:** SemVer is a contract between package authors and consumers. When you see `^1.6.0` in your package.json, it means "I trust this author to not break my code with minor updates." We cover SemVer in depth in the [Advanced Topics: Semantic Versioning](13-02-Semantic-Versioning) page.

> **Video:** [Semantic Versioning Explained](https://www.youtube.com/watch?v=QMUSkra7Blk) — Codevolution

```
2.4.1
│ │ │
│ │ └── Patch: bug fixes (safe to update)
│ └──── Minor: new features, no breaking changes (safe to update)
└────── Major: breaking changes (may require code updates)
```

In `package.json`:
```json
"dependencies": {
    "axios": "^1.6.0",    // ^  = allows minor + patch updates (1.6.0 → 1.9.9)
    "lodash": "~4.17.0",  // ~  = allows patch updates only (4.17.0 → 4.17.99)
    "express": "4.18.2"   // no prefix = exact version only
}
```

---

## npm Scripts

Define custom commands in `package.json`:

```json
{
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js",
    "build": "tsc",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write src/"
  }
}
```

Run them:

```bash
npm start        # Special: no "run" needed
npm test         # Special: no "run" needed
npm run dev      # Custom scripts need "run"
npm run lint
npm run build
```

### Node --watch flag

Node.js 18+ has a built-in watch mode that restarts on file changes:

```json
"scripts": {
    "dev": "node --watch src/index.js"
}
```

---

## Popular Packages

Here are packages we'll use in this bootcamp:

### Utility
| Package | Purpose |
|---------|---------|
| `dotenv` | Load environment variables from .env |
| `dayjs` | Date manipulation (small, fast) |
| `uuid` | Generate unique IDs |
| `zod` | Schema validation |
| `lodash-es` | Utility functions |

### Backend
| Package | Purpose |
|---------|---------|
| `express` | Web server framework |
| `cors` | Cross-origin resource sharing |
| `helmet` | Security headers |
| `jsonwebtoken` | JWT authentication |
| `bcrypt` | Password hashing |
| `prisma` | Database ORM |

### Dev Tools
| Package | Purpose |
|---------|---------|
| `vitest` | Test runner |
| `eslint` | Code linting |
| `prettier` | Code formatting |
| `typescript` | Type safety |
| `husky` | Git hooks |

---

## Managing Packages

### Update packages

```bash
npm outdated              # See what's outdated
npm update                # Update within SemVer ranges
npx npm-check-updates -u # Update to latest (careful!)
npm install               # Apply updates
```

### Remove a package

```bash
npm uninstall axios
```

### List installed packages

```bash
npm list              # All dependencies (tree)
npm list --depth=0    # Top-level only
```

---

## npx — Run Without Installing

`npx` runs a package without installing it globally:

```bash
npx create-react-app my-app    # Don't install globally
npx eslint --init               # Run once
npx prettier --write .          # Format without installing
```

---

## Global vs Local

```bash
# Local (project-specific — preferred)
npm install eslint

# Global (system-wide — avoid when possible)
npm install -g nodemon
```

**Prefer local installs.** Use `npx` for one-off commands.

---

## Practice Exercise

1. Create a new project:
   ```bash
   mkdir npm-practice && cd npm-practice
   npm init -y
   ```

2. Install `dayjs` and `chalk` (for colored terminal output):
   ```bash
   npm install dayjs chalk
   ```

3. Create `index.js`:
   ```javascript
   import dayjs from "dayjs";
   import chalk from "chalk";

   const now = dayjs().format("MMMM D, YYYY h:mm A");
   console.log(chalk.blue(`Current time: ${now}`));
   console.log(chalk.green("✓ npm is working!"));
   console.log(chalk.red("✗ This is an error message"));
   ```

4. Add a start script to package.json and run it:
   ```bash
   npm start
   ```

---

## Summary

- `npm init -y` creates a new project
- `npm install <pkg>` adds a dependency
- `npm install -D <pkg>` adds a dev dependency
- `node_modules/` is never committed to Git
- `package-lock.json` is always committed
- npm scripts define your project's commands
- Use `npx` for one-off package execution
- Prefer local installs over global

---

**Next:** [4.3 Environment Variables →](04-03-Environment-Variables)
