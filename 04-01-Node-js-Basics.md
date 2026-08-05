# 4.1 Node.js Basics

## What is Node.js (Revisited)?

You installed Node.js in Section 1. Now let's understand it properly.

**Node.js** is a runtime that lets JavaScript run outside the browser. It's built on Chrome's V8 engine — the same engine that runs JavaScript in Chrome, but without the browser.

**What Node.js adds that browsers don't have:**
- File system access (read/write files)
- Network capabilities (create servers)
- Operating system info
- Process management
- Full access to npm packages

**What Node.js doesn't have that browsers have:**
- No `window` object
- No `document` (no DOM)
- No browser APIs (alert, localStorage, etc.)

---

## Setup

```bash
cd ~/projects/bootcamp
mkdir -p section-04-nodejs
cd section-04-nodejs
code .
```

---

## The Module System

Node.js organizes code into **modules** — separate files that export/import functionality.

> **Video:** [JavaScript Modules in 100 Seconds](https://www.youtube.com/watch?v=qgRUr-YUk1Q) — Fireship

> **Video:** [ES Modules in Node.js — Complete Guide](https://www.youtube.com/watch?v=KMyoMD3TtEk) — Codevolution

> **Video:** [CommonJS vs ES Modules — The Difference](https://www.youtube.com/watch?v=mK54Cn4ceac) — Fireship

---

### Why Two Module Systems Exist

JavaScript originally had no module system. Node.js invented **CommonJS** in 2009 to solve this. Then the JavaScript standard added **ES Modules** in 2015. Now both coexist — and you need to understand both.

| | CommonJS (CJS) | ES Modules (ESM) |
|---|---|---|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Created | 2009 (Node.js) | 2015 (JavaScript standard) |
| Loading | Synchronous (blocking) | Asynchronous (non-blocking) |
| Where it works | Node.js only | Browsers + Node.js |
| File extension | `.js` (default) or `.cjs` | `.mjs` or `.js` with `"type": "module"` |
| Tree-shaking | Not possible (bundlers can't optimize) | Possible (unused exports removed) |
| Top-level await | Not supported | Supported |
| Status | Legacy (still widely used) | Modern standard (recommended) |

---

### How Node.js Decides Which System to Use

Node.js looks at these signals:

```
1. File extension:
   - .mjs → always ESM
   - .cjs → always CJS
   - .js  → depends on package.json "type" field

2. package.json "type" field:
   - "type": "module"  → all .js files are ESM
   - "type": "commonjs" → all .js files are CJS (default if no "type" field)
   - No "type" field → defaults to CJS
```

**This is why we add `"type": "module"` to every project** — it tells Node.js to treat `.js` files as ES Modules.

---

### ES Modules (Modern — we use this throughout)

Create `package.json` first:
```bash
npm init -y
```

Add `"type": "module"` to `package.json`:
```json
{
  "name": "section-04-nodejs",
  "type": "module"
}
```

Now create modules:

**math.js** (exporting)
```javascript
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;

// Default export (one per file)
const calculator = { add, subtract, multiply };
export default calculator;
```

**app.js** (importing)
```javascript
// Named imports
import { add, subtract } from "./math.js";

console.log(add(5, 3));      // 8
console.log(subtract(10, 4)); // 6

// Default import
import calculator from "./math.js";
console.log(calculator.multiply(3, 4)); // 12

// Import all
import * as math from "./math.js";
console.log(math.add(1, 2)); // 3
```

Run it:
```bash
node app.js
```

---

### CommonJS (older style — you WILL encounter this)

You don't write new code in CJS, but you'll see it in:
- Older Node.js projects (pre-2020)
- Config files (`jest.config.js`, `.eslintrc.cjs`, `tailwind.config.cjs`)
- Some npm packages that haven't migrated
- Stack Overflow answers from before 2020

```javascript
// math.js (CJS)
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

module.exports = { add, subtract };
// or: exports.add = add;

// app.js (CJS)
const { add, subtract } = require("./math");
// or: const math = require("./math");

console.log(add(5, 3)); // 8
```

### Recognizing Each System

```javascript
// If you see require() and module.exports → CJS
const express = require("express");
module.exports = router;

// If you see import/export → ESM
import express from "express";
export default router;
```

---

### Interop: Using CJS Packages in ESM Projects

Most npm packages still ship CJS (or both). ESM can import CJS:

```javascript
// ✓ Works — importing a CJS package from ESM
import express from "express";       // express ships CJS, but this works
import chalk from "chalk";           // chalk v5+ is ESM-only
import dayjs from "dayjs";           // dayjs ships CJS, import still works
```

Node.js handles this automatically for default imports. Named imports from CJS are trickier:

```javascript
// ✗ May not work — CJS named exports
import { Router } from "express";    // Sometimes fails

// ✓ Workaround — import default, then destructure
import express from "express";
const { Router } = express;
```

### Using ESM Packages in CJS Projects

This is harder — you can't `require()` an ESM package:

```javascript
// ✗ Doesn't work — can't require() ESM
const chalk = require("chalk");  // Error: require() of ES Module not supported

// ✓ Workaround — dynamic import()
const chalk = await import("chalk");  // Works but needs top-level await or async wrapper
```

> **Note:** This is why some packages maintain dual builds (CJS + ESM) via `"exports"` field in package.json. When you publish your own packages (Section 12.3), you'll output both formats with `tsup`.

---

### Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `SyntaxError: Cannot use import statement outside a module` | File is treated as CJS but you used `import` | Add `"type": "module"` to package.json |
| `ReferenceError: require is not defined in ES module` | File is ESM but you used `require()` | Change to `import` syntax |
| `ERR_REQUIRE_ESM` | Trying to `require()` an ESM-only package | Use `import()` or upgrade your project to ESM |
| `__dirname is not defined` | `__dirname` doesn't exist in ESM | Use `import.meta.url` (see below) |

### ESM Equivalents for CJS Globals

```javascript
// CJS has these globals — ESM does not:
// __dirname, __filename, require

// ESM equivalents:
import { fileURLToPath } from "url";
import { dirname } from "path";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

// Dynamic import (replacement for require in ESM)
const module = await import("./dynamic-module.js");
```

---

### Config Files: Why .cjs Still Exists

Some tools don't support ESM configs yet. Use `.cjs` extension for those:

```
eslint.config.js        ← ESM (flat config supports it)
vitest.config.ts        ← ESM (Vite-based tools all support ESM)
jest.config.cjs         ← CJS (Jest historically needed CJS)
tailwind.config.cjs     ← CJS (older Tailwind versions)
commitlint.config.cjs   ← CJS (some tools still need it)
```

The `.cjs` extension forces Node.js to treat the file as CommonJS regardless of the `"type"` field.

The `.mjs` extension forces Node.js to treat the file as ES Module regardless of the `"type"` field. You'll see it in:
- Projects that don't set `"type": "module"` but need one ESM file
- Config files for tools that expect ESM: `vite.config.mjs`, `next.config.mjs`
- Library packages that ship both formats (`.mjs` for ESM consumers, `.cjs` for CJS consumers)

```
mypackage/
├── dist/
│   ├── index.mjs    ← ESM build (import)
│   ├── index.cjs    ← CJS build (require)
│   └── index.d.ts   ← TypeScript types
└── package.json
```

```json
// package.json "exports" field (dual package)
{
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  }
}
```

> **Practical advice:** If your project has `"type": "module"` (ours does), you never need `.mjs` — all `.js` files are already ESM. Use `.mjs`/`.cjs` only when you need to override the default in specific files.

---

### Making the Decision for New Projects

**Always use ES Modules for new projects.** Here's why:

- ✅ Official JavaScript standard (not going away)
- ✅ Works in browsers AND Node.js
- ✅ Enables tree-shaking (smaller bundles)
- ✅ Top-level `await` support
- ✅ All modern tools support it (Vite, Vitest, ESLint 9+, etc.)
- ✅ Better static analysis (IDE auto-complete)

The only time you'd start a CJS project today is if you're contributing to a legacy codebase that can't migrate.

We'll use **ES Modules** throughout this bootcamp.

---

## Built-in Modules

Node.js comes with useful modules — no installation needed.

### File System (fs)

```javascript
import { readFile, writeFile, mkdir, readdir } from "fs/promises";

// Read a file
const content = await readFile("./data.txt", "utf-8");
console.log(content);

// Write a file
await writeFile("./output.txt", "Hello from Node.js!");

// Create a directory
await mkdir("./new-folder", { recursive: true });

// List files in a directory
const files = await readdir("./");
console.log(files);
```

**Note:** Use `fs/promises` for the async/await version (not the callback-based `fs`).

### Path

```javascript
import path from "path";

// Join paths safely (handles OS differences)
const filePath = path.join("users", "alice", "documents", "file.txt");
// "users/alice/documents/file.txt"

// Get file extension
console.log(path.extname("photo.jpg"));  // ".jpg"

// Get filename without extension
console.log(path.basename("photo.jpg", ".jpg")); // "photo"

// Get directory name
console.log(path.dirname("/home/user/file.txt")); // "/home/user"

// Resolve absolute path
console.log(path.resolve("./src")); // "/full/path/to/src"
```

### OS

```javascript
import os from "os";

console.log(os.platform()); // "darwin", "win32", "linux"
console.log(os.homedir());  // "/Users/yourname"
console.log(os.cpus().length); // Number of CPU cores
console.log(os.totalmem()); // Total memory in bytes
```

### URL

```javascript
const myUrl = new URL("https://jsonplaceholder.typicode.com:443/posts?userId=1&_limit=5#comments");

console.log(myUrl.hostname);        // "jsonplaceholder.typicode.com"
console.log(myUrl.port);            // "443"
console.log(myUrl.pathname);        // "/posts"
console.log(myUrl.searchParams.get("userId")); // "1"
console.log(myUrl.hash);            // "#comments"
```

---

## Process Object

The `process` object gives info about the current Node.js process:

```javascript
// Current working directory
console.log(process.cwd());

// Command line arguments
// Run: node app.js hello world
console.log(process.argv); // ["/path/to/node", "/path/to/app.js", "hello", "world"]

// Environment variables
console.log(process.env.HOME);
console.log(process.env.NODE_ENV);

// Exit the process
process.exit(0); // 0 = success, 1 = error

// Node.js version
console.log(process.version); // "v20.11.0"
```

---

## Reading Command Line Arguments

```javascript
// app.js
const args = process.argv.slice(2); // Remove node path and file path

const name = args[0] || "World";
console.log(`Hello, ${name}!`);
```

```bash
node app.js Alice
# Output: Hello, Alice!
```

---

## Working with JSON Files

A common pattern — read config or data from JSON:

```javascript
import { readFile, writeFile } from "fs/promises";

// Read JSON
const rawData = await readFile("./data.json", "utf-8");
const data = JSON.parse(rawData);
console.log(data);

// Modify and write back
data.updatedAt = new Date().toISOString();
await writeFile("./data.json", JSON.stringify(data, null, 2));
```

---

## Event Emitter

Node.js uses an event-driven architecture:

```javascript
import { EventEmitter } from "events";

const emitter = new EventEmitter();

// Listen for an event
emitter.on("userCreated", (user) => {
    console.log(`Welcome email sent to ${user.email}`);
});

emitter.on("userCreated", (user) => {
    console.log(`User ${user.name} added to database`);
});

// Emit (trigger) the event
emitter.emit("userCreated", { name: "Alice", email: "alice@example.com" });
```

---

## Practical Example: File Organizer

```javascript
import { readdir, mkdir, rename } from "fs/promises";
import path from "path";

const organizeFiles = async (directory) => {
    const files = await readdir(directory);

    for (const file of files) {
        const ext = path.extname(file).toLowerCase().slice(1);
        if (!ext) continue; // Skip folders

        const folder = path.join(directory, ext);
        await mkdir(folder, { recursive: true });

        const oldPath = path.join(directory, file);
        const newPath = path.join(folder, file);
        await rename(oldPath, newPath);

        console.log(`Moved: ${file} → ${ext}/`);
    }
};

const targetDir = process.argv[2] || "./messy-folder";
organizeFiles(targetDir);
```

---

## Summary

- Node.js runs JavaScript outside the browser
- Use ES Modules (`import`/`export`) with `"type": "module"`
- Built-in modules: `fs/promises`, `path`, `os`, `url`, `events`
- `process` gives access to CLI args, env vars, and current directory
- `fs/promises` for async file operations
- `path.join()` for cross-platform file paths

---

**Next:** [4.2 npm and Package Management →](04-02-npm-and-Package-Management)
