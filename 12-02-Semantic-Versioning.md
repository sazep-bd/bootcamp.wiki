# 12.2 Semantic Versioning

## What is Semantic Versioning?

**Semantic Versioning (SemVer)** is a versioning convention used by virtually every npm package, API, and software release. Understanding it makes you a more professional developer.

> **Video:** [Semantic Versioning Explained](https://www.youtube.com/watch?v=QMUSkra7Blk) — Codevolution

> **Video:** [SemVer in 100 Seconds](https://www.youtube.com/watch?v=fgeXaNHMaHs) — Beyond Fireship

---

## The Format

```
MAJOR.MINOR.PATCH

  2.4.1
  │ │ │
  │ │ └── PATCH: Bug fixes, no new features, fully backward-compatible
  │ └──── MINOR: New features added, backward-compatible (existing code still works)
  └────── MAJOR: Breaking changes (existing code may need updates)
```

---

## What Each Increment Means

### PATCH (2.4.0 → 2.4.1)

Safe to update blindly. Nothing breaks.

- Fixed a typo in an error message
- Fixed an edge-case bug
- Performance improvement (same behavior)

### MINOR (2.4.1 → 2.5.0)

Safe to update. New things are available, old things still work.

- Added a new function or endpoint
- Added optional parameters to existing functions
- Deprecated (but not removed) an old function

### MAJOR (2.5.0 → 3.0.0)

**May break your code.** Read the changelog before updating.

- Renamed or removed a function
- Changed function parameters
- Changed return types
- Dropped support for a Node.js version
- Restructured the API

---

## Range Specifiers in package.json

```json
"dependencies": {
  "axios": "^1.6.0",
  "lodash": "~4.17.21",
  "express": "4.18.2"
}
```

| Prefix | Meaning | Allows | Example: `^1.6.0` |
|--------|---------|--------|-------------------|
| `^` (caret) | Compatible with version | Minor + Patch | 1.6.0 → 1.99.99 |
| `~` (tilde) | Approximately equivalent | Patch only | 1.6.0 → 1.6.99 |
| (none) | Exact version | Nothing | 1.6.0 only |
| `*` | Any version | Everything | Latest |
| `>=1.0.0` | Range | Anything above | 1.0.0+ |

**Best practice:** Use `^` (default when `npm install`) for most packages. Use exact versions for critical dependencies where any change is risky.

> **Note:** `package-lock.json` locks exact versions regardless of the range in `package.json`. The lock file guarantees identical installs. The range only matters when you run `npm update`.

---

## Pre-release Versions

```
1.0.0-alpha.1    ← Unstable, incomplete
1.0.0-beta.1     ← Feature-complete, may have bugs
1.0.0-rc.1       ← Release candidate, nearly final
1.0.0            ← Stable release
```

Release order: `alpha → beta → rc → stable`

---

## How Teams Use SemVer

### For Libraries/Packages

```
v1.0.0 — Initial stable release
v1.1.0 — Added `retry` option to requests
v1.1.1 — Fixed timeout not being respected
v1.2.0 — Added `onProgress` callback
v2.0.0 — Changed `options` parameter from object to named args (BREAKING)
```

### For APIs

```
/api/v1/users    ← Version 1 (old clients use this)
/api/v2/users    ← Version 2 (new response format — BREAKING)
```

### For Applications (less strict)

Apps that aren't consumed as libraries often use:
- Date-based: `2025.01.15`
- Sprint-based: `sprint-42`
- Or SemVer where MAJOR = redesign, MINOR = feature, PATCH = bugfix

---

## Automating Versioning

### With npm (Manual)

```bash
npm version patch   # 1.0.0 → 1.0.1
npm version minor   # 1.0.1 → 1.1.0
npm version major   # 1.1.0 → 2.0.0
```

This updates `package.json` and creates a git tag.

---

## semantic-release (Industry Tool)

**semantic-release** is an open-source tool that fully automates versioning and package publishing. It's used by major projects like Angular, Ember, and countless companies.

> **Video:** [Automate Versioning with semantic-release](https://www.youtube.com/watch?v=QZdY4XYhqFg) — freeCodeCamp

> **Video:** [semantic-release — How to Set Up](https://www.youtube.com/watch?v=b2wrmDSh4qo) — Kodaps Academy

### What It Does

When you merge to `main`, semantic-release:

1. Analyzes commit messages since the last release
2. Determines the next version (patch, minor, or major)
3. Generates release notes / CHANGELOG
4. Publishes to npm (if configured)
5. Creates a GitHub Release with notes
6. Tags the commit with the version

**You never run `npm version` or `npm publish` manually.** The CI does it all based on your commits.

### How Commits Map to Versions

| Commit message | Version bump |
|---------------|-------------|
| `fix: resolve login crash` | Patch (1.0.0 → 1.0.1) |
| `feat: add dark mode` | Minor (1.0.1 → 1.1.0) |
| `feat!: redesign config API` | Major (1.1.0 → 2.0.0) |
| `feat: new option\n\nBREAKING CHANGE: removed old flag` | Major |
| `docs: update readme` | No release |
| `chore: update deps` | No release |

### Setup

```bash
npm install -D semantic-release @semantic-release/changelog @semantic-release/git
```

**package.json** (or `.releaserc.json`):

```json
{
  "release": {
    "branches": ["main"],
    "plugins": [
      "@semantic-release/commit-analyzer",
      "@semantic-release/release-notes-generator",
      "@semantic-release/changelog",
      "@semantic-release/npm",
      "@semantic-release/github",
      [
        "@semantic-release/git",
        {
          "assets": ["CHANGELOG.md", "package.json"],
          "message": "chore(release): ${nextRelease.version} [skip ci]"
        }
      ]
    ]
  }
}
```

### Plugin Breakdown

| Plugin | What it does |
|--------|-------------|
| `commit-analyzer` | Reads commits, determines bump type |
| `release-notes-generator` | Creates readable release notes |
| `changelog` | Updates CHANGELOG.md file |
| `npm` | Publishes to npm registry |
| `github` | Creates GitHub Release with notes |
| `git` | Commits updated CHANGELOG + package.json back |

### GitHub Actions Integration

**.github/workflows/release.yml:**

```yaml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write
  issues: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for commit analysis
          persist-credentials: false

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci
      - run: npm test

      - name: Semantic Release
        run: npx semantic-release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Required Secrets

| Secret | Where to get it |
|--------|----------------|
| `GITHUB_TOKEN` | Automatic (GitHub provides it) |
| `NPM_TOKEN` | npm → Access Tokens → Generate (Automation type) |

### What Happens in Practice

```
Developer merges PR with commits:
  - "fix: handle empty array in search"
  - "feat: add pagination to /posts"

semantic-release runs on main:
  → Detects "feat:" → minor bump
  → Version: 1.3.0 → 1.4.0
  → Updates CHANGELOG.md
  → Publishes to npm as 1.4.0
  → Creates GitHub Release "v1.4.0" with notes
  → Done! Zero manual steps.
```

### Dry Run (test without publishing)

```bash
npx semantic-release --dry-run
```

### Exercise: Set Up semantic-release

1. Create a small utility package (or use the one from 13.2)
2. Install semantic-release and plugins
3. Add the `.releaserc.json` config
4. Add the GitHub Actions workflow
5. Get an npm token and add as a repo secret
6. Merge a commit with `feat: initial feature`
7. Watch the release happen automatically
8. Check: npm page updated? GitHub Release created? CHANGELOG updated?

---

## Practice

1. Given version `3.2.1`:
   - You fix a crash → what's the new version?
   - You add a new endpoint → what's the new version?
   - You rename a function parameter → what's the new version?

2. In your `package.json`, what does `"react": "^18.2.0"` allow?
   - Can it install 18.3.0? (Yes)
   - Can it install 19.0.0? (No)
   - Can it install 18.2.5? (Yes)

3. Run `npm version minor` in one of your projects and observe what changes.

---

## Summary

- SemVer: MAJOR.MINOR.PATCH
- PATCH = bugfix, MINOR = new feature, MAJOR = breaking change
- `^` allows minor+patch, `~` allows patch only
- `package-lock.json` locks exact versions
- **semantic-release** automates versioning based on conventional commits
- Zero manual version bumps in professional workflows — CI handles it
- Essential knowledge for publishing packages and working in teams

---

**Next:** [13.3 Publishing npm Modules →](12-03-Publishing-npm-Modules)
