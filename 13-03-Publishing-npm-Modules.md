# 13.2 Publishing npm Modules

## Why Publish?

Publishing npm packages lets you:
- Share reusable code across your own projects
- Contribute to the open-source community
- Build a professional reputation
- Understand how the packages you use every day work

> **Video:** [How to Create and Publish an NPM Package](https://www.youtube.com/watch?v=J4b_T-qH3BY) — Web Dev Simplified

> **Video:** [Publishing npm Packages — Full Guide](https://www.youtube.com/watch?v=xnfdm-s8adI) — Traversy Media

---

## Step 1: Create an npm Account

```bash
npm adduser
# Or sign up at https://www.npmjs.com/signup
```

Verify:
```bash
npm whoami
# → your-username
```

---

## Step 2: Initialize Your Package

```bash
mkdir my-utils && cd my-utils
npm init
```

Fill in the prompts or use `npm init -y` and edit manually:

```json
{
  "name": "@yourusername/my-utils",
  "version": "1.0.0",
  "description": "My utility functions",
  "main": "dist/index.js",
  "module": "dist/index.mjs",
  "types": "dist/index.d.ts",
  "type": "module",
  "files": ["dist"],
  "scripts": {
    "build": "tsup src/index.ts --format cjs,esm --dts",
    "prepublishOnly": "npm run build"
  },
  "keywords": ["utils", "helpers"],
  "author": "Your Name",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/yourusername/my-utils"
  }
}
```

> **Note:** Use a **scoped package name** (`@yourusername/my-utils`) to avoid naming conflicts. Scoped packages are free to publish publicly on npm.

---

## Step 3: Write Your Code

**src/index.ts:**

```typescript
export function slugify(text: string): string {
  return text
    .toLowerCase()
    .trim()
    .replace(/[^\w\s-]/g, "")
    .replace(/[\s_-]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

export function truncate(text: string, maxLength: number): string {
  if (text.length <= maxLength) return text;
  return text.slice(0, maxLength - 3) + "...";
}

export function formatCurrency(cents: number, currency = "USD"): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency,
  }).format(cents / 100);
}
```

---

## Step 4: Build with tsup

**tsup** is the simplest way to bundle a library (handles CJS, ESM, and TypeScript declarations):

```bash
npm install -D tsup typescript
```

**tsup.config.ts:**

```typescript
import { defineConfig } from "tsup";

export default defineConfig({
  entry: ["src/index.ts"],
  format: ["cjs", "esm"],
  dts: true,
  clean: true,
});
```

Build:
```bash
npm run build
```

This creates `dist/` with:
- `index.js` (CommonJS)
- `index.mjs` (ES Module)
- `index.d.ts` (TypeScript types)

---

## Step 5: Test Before Publishing

```bash
# Preview what will be published
npm pack --dry-run

# Test locally in another project
npm link
# In the consumer project:
npm link @yourusername/my-utils
```

---

## Step 6: Publish

```bash
# First time (public scoped package)
npm publish --access public

# Subsequent updates
npm version patch  # or minor, major
npm publish
```

Your package is now live at: `https://www.npmjs.com/package/@yourusername/my-utils`

Anyone can install it:
```bash
npm install @yourusername/my-utils
```

---

## Automating with GitHub Actions

**.github/workflows/publish.yml:**

```yaml
name: Publish to npm

on:
  push:
    tags:
      - "v*"

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: "https://registry.npmjs.org"

      - run: npm ci
      - run: npm run build
      - run: npm test

      - run: npm publish --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**Workflow:**
1. `npm version minor` (bumps version, creates git tag)
2. `git push --tags` (triggers the workflow)
3. GitHub Actions builds, tests, and publishes automatically

---

## Using semantic-release (Fully Automated)

No manual version bumps — commits drive versioning:

```bash
npm install -D semantic-release
```

```yaml
# In GitHub Actions
- name: Semantic Release
  run: npx semantic-release
  env:
    NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Commit `feat: add formatDate` → auto-publishes as minor bump.
Commit `fix: handle null input` → auto-publishes as patch bump.

---

## Package Quality Checklist

Before publishing, ensure:

- [ ] `README.md` with usage examples
- [ ] Tests pass (`npm test`)
- [ ] TypeScript declarations included
- [ ] `files` field in package.json (only ship `dist/`)
- [ ] `.npmignore` or `files` excludes tests, src, configs
- [ ] `LICENSE` file (MIT is standard for open source)
- [ ] `repository` field points to GitHub
- [ ] Proper `keywords` for discoverability

---

## Summary

- npm is the world's largest package registry
- Scoped names (`@user/pkg`) avoid conflicts
- Use `tsup` to build CJS + ESM + types in one step
- `npm version` + `npm publish` for manual releases
- `semantic-release` for fully automated publishing from CI
- Always include README, types, and license

---

**Next:** [13.4 Publishing Docker Containers →](13-04-Publishing-Docker-Containers)
