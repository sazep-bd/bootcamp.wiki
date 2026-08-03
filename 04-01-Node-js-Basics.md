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

> **Note:** There are two module systems in JavaScript. **CommonJS** (`require`/`module.exports`) was created for Node.js in 2009. **ES Modules** (`import`/`export`) is the official JavaScript standard added in 2015. We use ES Modules — they work in both browsers and Node.js and are the modern standard.

### ES Modules (Modern — we'll use this)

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

### CommonJS (older style — you'll see this in existing code)

```javascript
// math.js
const add = (a, b) => a + b;
module.exports = { add };

// app.js
const { add } = require("./math");
console.log(add(5, 3));
```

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
