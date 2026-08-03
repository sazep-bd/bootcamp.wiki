# 9.2 Prettier Setup

## What is Prettier?

**Prettier** is an opinionated code formatter. It reformats your code to be consistent — indentation, quotes, semicolons, line length — so your team never argues about style.

ESLint finds bugs; Prettier handles formatting. They work together.

---

## Setup

```bash
npm install -D prettier eslint-config-prettier
```

`eslint-config-prettier` disables ESLint formatting rules that conflict with Prettier.

**.prettierrc:**

```json
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

**.prettierignore:**

```
node_modules/
dist/
build/
coverage/
.next/
*.min.js
package-lock.json
```

**package.json scripts:**

```json
"scripts": {
  "format": "prettier --write .",
  "format:check": "prettier --check ."
}
```

---

## Integrate with ESLint

Add `eslint-config-prettier` to your ESLint config (must be last to override):

```javascript
import js from "@eslint/js";
import prettier from "eslint-config-prettier";

export default [
  js.configs.recommended,
  // ... your rules ...
  prettier, // Must be last
];
```

---

## VS Code Integration

With the Prettier extension installed, add to settings:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

Now every time you save, Prettier formats your file automatically.

---

## Summary

- Prettier handles all code formatting automatically
- Configure once in `.prettierrc`, never debate style again
- Use `eslint-config-prettier` to avoid conflicts
- Format on save with the VS Code extension

---

**Next:** [9.3 Git Hooks with Husky →](09-03-Git-Hooks-with-Husky)
