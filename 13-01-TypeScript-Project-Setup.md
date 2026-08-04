# 13.1 TypeScript Project Setup

## From Introduction to Mastery

Section 9.5 introduced TypeScript basics — types, interfaces, and generics. This section takes you to professional-level TypeScript, covering everything you need to work in a TypeScript-first codebase.

> **Video:** [No BS TypeScript — Full Course](https://www.youtube.com/watch?v=LKVHFHJsiO0) — Jack Herrington (advanced patterns, real-world)

> **Video:** [TypeScript Full Course for Beginners to Advanced](https://www.youtube.com/watch?v=gieEQFIfgYc) — Dave Gray

---

## Setting Up a TypeScript Project from Scratch

### Node.js + TypeScript

```bash
mkdir ts-project && cd ts-project
npm init -y
npm install -D typescript @types/node tsx
npx tsc --init
```

**tsconfig.json** (modern, strict):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**package.json scripts:**

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "typecheck": "tsc --noEmit"
  }
}
```

### Key tsconfig Options Explained

| Option | What it does | Why |
|--------|-------------|-----|
| `strict: true` | Enables all strict checks | Catches the most bugs |
| `noUncheckedIndexedAccess` | Array/object indexing returns `T \| undefined` | Prevents runtime crashes |
| `noUnusedLocals` | Error on unused variables | Keeps code clean |
| `exactOptionalPropertyTypes` | Distinguishes `undefined` from "missing" | More precise types |
| `declaration` | Generates `.d.ts` type files | Needed for libraries |
| `sourceMap` | Maps compiled JS back to TS | Better debugging |

> **Note:** Always start with `strict: true`. Some teams disable it for legacy codebases, but new projects should never ship without it. It's the difference between "TypeScript that catches bugs" and "TypeScript that's just annoying annotations."

---

## Running TypeScript

### Development (no compile step)

**tsx** runs TypeScript directly (no `tsc` needed):

```bash
# Run once
npx tsx src/index.ts

# Watch mode (restart on changes)
npx tsx watch src/index.ts
```

### Production (compile first)

```bash
npm run build    # Compiles to dist/
npm start        # Runs compiled JavaScript
```

---

## React + TypeScript (Vite)

```bash
npm create vite@latest my-app -- --template react-ts
```

This gives you a fully configured React + TypeScript project.

---

## Express + TypeScript

```bash
npm install express
npm install -D @types/express
```

```typescript
import express, { Request, Response, NextFunction } from "express";

const app = express();
app.use(express.json());

app.get("/api/health", (req: Request, res: Response) => {
  res.json({ status: "ok" });
});

app.listen(3000, () => console.log("Server running"));
```

---

## Type-Checking in CI

Add to your CI pipeline:

```yaml
- name: Type check
  run: npm run typecheck
```

This catches type errors without building — fast feedback.

---

## Summary

- Use `strict: true` + `noUncheckedIndexedAccess` for maximum safety
- `tsx` for development (instant, no compile)
- `tsc` for production builds
- Install `@types/xxx` for type definitions of JS libraries
- Add `typecheck` to CI for early error detection

---

**Next:** [14.2 Advanced Types →](13-02-Advanced-Types)
