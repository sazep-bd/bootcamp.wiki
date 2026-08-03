# 9.1 ESLint Setup

## What is ESLint?

**ESLint** is a linting tool that finds and fixes problems in your JavaScript code. It catches bugs, enforces code style, and keeps your codebase consistent.

---

## Setup (Flat Config — ESLint 9+)

```bash
npm install -D eslint @eslint/js eslint-plugin-react-hooks eslint-plugin-react-refresh
```

**eslint.config.js:**

```javascript
import js from "@eslint/js";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";

export default [
  { ignores: ["dist/", "node_modules/", "coverage/"] },
  js.configs.recommended,
  {
    files: ["**/*.{js,jsx}"],
    languageOptions: {
      ecmaVersion: "latest",
      sourceType: "module",
      parserOptions: { ecmaFeatures: { jsx: true } },
    },
    plugins: {
      "react-hooks": reactHooks,
      "react-refresh": reactRefresh,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
      "no-unused-vars": ["warn", { argsIgnorePattern: "^_" }],
      "no-console": "warn",
      "prefer-const": "error",
      "no-var": "error",
      eqeqeq: ["error", "always"],
    },
  },
];
```

**package.json scripts:**

```json
"scripts": {
  "lint": "eslint src/",
  "lint:fix": "eslint src/ --fix"
}
```

Run:
```bash
npm run lint         # See problems
npm run lint:fix     # Auto-fix what it can
```

---

## Key Rules

| Rule | What it catches |
|------|----------------|
| `no-unused-vars` | Variables declared but never used |
| `no-console` | `console.log` left in code |
| `prefer-const` | `let` used when value never changes |
| `eqeqeq` | `==` instead of `===` |
| `no-var` | Old `var` declarations |
| `react-hooks/rules-of-hooks` | Invalid hook usage |
| `react-hooks/exhaustive-deps` | Missing useEffect dependencies |

---

## VS Code Integration

With the ESLint extension installed, errors appear as you type — red/yellow underlines with suggestions. Enable auto-fix on save:

```json
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

---

## Summary

- ESLint catches bugs and enforces consistency
- Flat config (`eslint.config.js`) is the modern format
- Auto-fix handles many issues automatically
- VS Code integration shows errors in real-time

---

**Next:** [9.2 Prettier Setup →](09-02-Prettier-Setup)
