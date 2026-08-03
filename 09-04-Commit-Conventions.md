# 9.4 Commit Conventions

## Why Commit Conventions?

Consistent commit messages make your Git history readable, searchable, and automatable. They enable:
- Automatic changelogs
- Semantic versioning
- Easy history browsing

---

## Conventional Commits

The standard format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting (no logic change) |
| `refactor` | Code change that neither fixes nor adds |
| `test` | Adding or updating tests |
| `chore` | Build tools, dependencies, configs |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |

### Examples

```
feat(auth): add password reset flow
fix(posts): prevent duplicate slugs on creation
docs: update API endpoint documentation
refactor(cart): extract discount calculation
test(api): add tests for user registration
chore: upgrade eslint to v9
```

---

## Setup commitlint

Enforce conventions automatically:

```bash
npm install -D @commitlint/cli @commitlint/config-conventional
```

**commitlint.config.js:**

```javascript
export default { extends: ["@commitlint/config-conventional"] };
```

Add a Husky hook:

**.husky/commit-msg:**

```bash
npx --no -- commitlint --edit $1
```

Now invalid commit messages are rejected:
```bash
git commit -m "updated stuff"      # ✗ Rejected
git commit -m "fix: resolve login crash" # ✓ Accepted
```

---

## Summary

- Conventional Commits: `type(scope): description`
- commitlint enforces the format via Git hooks
- Clean history enables automation (changelogs, releases)
- Types: feat, fix, docs, style, refactor, test, chore

---

**Next:** [9.5 TypeScript Introduction →](09-05-TypeScript-Introduction)
