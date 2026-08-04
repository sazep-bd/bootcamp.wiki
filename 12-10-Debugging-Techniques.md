# 12.10 Debugging Techniques

## Beyond console.log

Every developer debugs daily. Knowing the right tools turns hours of frustration into minutes.

> **Video:** [Debugging JavaScript — Chrome DevTools](https://www.youtube.com/watch?v=AX7uybwukkk) — Google Chrome Developers

> **Video:** [VS Code Debugging in 5 Minutes](https://www.youtube.com/watch?v=7qZXz1JBIl8) — James Q Quick

---

## Console Methods (Beyond .log)

```javascript
// Structured data
console.table([{ name: "Alice", age: 28 }, { name: "Bob", age: 32 }]);

// Grouped output
console.group("User Processing");
console.log("Fetching user...");
console.log("Validating...");
console.groupEnd();

// Timing
console.time("fetchUsers");
await fetchUsers();
console.timeEnd("fetchUsers"); // "fetchUsers: 142ms"

// Conditional (only logs if condition is false)
console.assert(user !== null, "User should not be null!", { user });

// Stack trace
console.trace("How did we get here?");

// Count calls
console.count("render"); // "render: 1", "render: 2", etc.

// Styled output
console.log("%c ERROR ", "background: red; color: white; font-weight: bold", message);
```

---

## VS Code Debugger

### Setup for Node.js

**.vscode/launch.json:**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Server",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "envFile": "${workspaceFolder}/.env",
      "restart": true
    },
    {
      "name": "Debug Current File",
      "type": "node",
      "request": "launch",
      "program": "${file}"
    },
    {
      "name": "Debug Tests",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/.bin/vitest",
      "args": ["run", "${relativeFile}"]
    }
  ]
}
```

### Key Features

| Feature | Shortcut | What it does |
|---------|----------|-------------|
| Breakpoint | Click line number gutter | Pauses execution at that line |
| Step Over | F10 | Execute line, move to next |
| Step Into | F11 | Enter function call |
| Step Out | Shift+F11 | Exit current function |
| Continue | F5 | Run until next breakpoint |
| Watch | Add variable to Watch panel | Monitor value changes |
| Conditional breakpoint | Right-click gutter | Only pause when condition is true |

### Conditional Breakpoints

Right-click a breakpoint → "Edit Breakpoint" → add condition:

```javascript
// Only pause when userId is "user-42"
userId === "user-42"

// Only pause on the 5th iteration
i === 4
```

---

## Browser DevTools Debugging

### Sources Tab (Breakpoints in Browser)

1. Open DevTools → Sources tab
2. Find your file in the file tree
3. Click a line number to set a breakpoint
4. Interact with the page — execution pauses
5. Inspect variables in the Scope panel

### Network Tab (API Debugging)

- Filter by XHR/Fetch to see only API calls
- Click a request → Headers (what was sent), Response (what came back)
- Right-click → "Copy as cURL" to replay in terminal

### Performance Tab

Record interactions to find slow operations (renders, scripts, layout).

---

## Debugging Async Code

```javascript
// Add breakpoints in .then() or after await
const data = await fetchUsers(); // ← breakpoint here
console.log(data);               // Inspect 'data' in debugger

// Catch unhandled rejections globally
process.on("unhandledRejection", (reason, promise) => {
  console.error("Unhandled rejection:", reason);
});
```

---

## Source Maps

Source maps connect compiled/minified code back to your original source:

```json
// tsconfig.json
{ "compilerOptions": { "sourceMap": true } }

// vite.config.js
export default { build: { sourcemap: true } }
```

With source maps, breakpoints work in your TypeScript/JSX files (not the compiled JS).

---

## Debugging Strategies

1. **Reproduce first** — can you make it happen consistently?
2. **Read the error** — the message usually tells you what's wrong
3. **Binary search** — comment out half the code, see if error persists
4. **Check assumptions** — log the value you THINK something is
5. **Rubber duck** — explain the problem out loud (often reveals the answer)
6. **git bisect** — find which commit introduced the bug

```bash
git bisect start
git bisect bad          # Current commit is broken
git bisect good abc123  # This old commit was working
# Git checks out midpoints, you test each one
git bisect reset        # When done
```

---

## Summary

- Use `console.table`, `.time`, `.group`, `.assert` — not just `.log`
- VS Code debugger with breakpoints is 10x faster than console.log
- Conditional breakpoints for specific cases
- Source maps connect compiled code to original source
- Network tab for API debugging, Sources tab for JS debugging
- Strategy: reproduce → read error → isolate → fix

---

**Next:** [13.11 HTTP Deep Dive →](12-11-HTTP-Deep-Dive)
