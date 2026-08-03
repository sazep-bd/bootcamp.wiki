# 1.2 Installing Node.js

## What is Node.js?

Node.js lets you run JavaScript outside of a web browser. Normally, JavaScript only runs inside browsers (Chrome, Firefox, etc.), but Node.js gives JavaScript the power to:

> **Video:** [Node.js Ultimate Beginner's Guide](https://www.youtube.com/watch?v=ENrzD9HAZK4) — Fireship

> **Video:** [What is Node.js? (Explained for Beginners)](https://www.youtube.com/watch?v=TlB_eWDSMt4) — Programming with Mosh

- Run on your computer as a standalone program
- Build web servers and APIs
- Access files on your computer
- Connect to databases
- And much more

When you install Node.js, you also get **npm** (Node Package Manager) — a tool for downloading and managing code libraries that other developers have built.

---

## Which Version to Install?

Node.js has two release tracks:

- **LTS (Long Term Support)** — Stable, recommended for most users
- **Current** — Latest features, may have bugs

**Always install the LTS version** unless you have a specific reason not to.

---

## Installation Method: nvm (Recommended)

We'll use **nvm** (Node Version Manager) because it lets you:
- Install multiple Node.js versions
- Switch between versions easily
- Avoid permission issues

### macOS / Linux

**Step 1: Install nvm**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

**Step 2: Restart your terminal** (close and reopen it)

**Step 3: Verify nvm is installed**

```bash
nvm --version
```

You should see a version number like `0.39.7`.

**Step 4: Install Node.js LTS**

```bash
nvm install --lts
```

**Step 5: Verify installation**

```bash
node --version
npm --version
```

You should see version numbers for both.

### Windows

**Step 1: Download nvm-windows**

Go to: https://github.com/coreybutler/nvm-windows/releases

Download and run the latest `nvm-setup.exe`.

**Step 2: Open a new terminal (Command Prompt or PowerShell)**

**Step 3: Install Node.js LTS**

```bash
nvm install lts
nvm use lts
```

**Step 4: Verify installation**

```bash
node --version
npm --version
```

---

## Alternative: Direct Installation

If you prefer not to use nvm:

1. Go to https://nodejs.org
2. Download the **LTS** version
3. Run the installer
4. Accept all defaults
5. Restart your terminal
6. Verify with `node --version`

---

## Test That It Works

Let's make sure Node.js is working:

**Step 1: Open your terminal**

**Step 2: Start the Node.js REPL (interactive mode)**

```bash
node
```

You'll see a `>` prompt. This is the Node.js REPL (Read-Eval-Print Loop).

**Step 3: Type some JavaScript**

```javascript
> 2 + 2
4

> "Hello, World!"
'Hello, World!'

> console.log("Node.js is working!")
Node.js is working!
undefined
```

**Step 4: Exit the REPL**

Press `Ctrl + D` or type `.exit`

---

## Run a JavaScript File

**Step 1: Create a file**

```bash
mkdir node-test
cd node-test
touch hello.js
```

**Step 2: Open the file in any text editor and add:**

```javascript
const name = "Bootcamp Student";
console.log(`Hello, ${name}! Welcome to Node.js.`);
console.log(`You are running Node.js version: ${process.version}`);
console.log(`Current time: ${new Date().toLocaleString()}`);
```

**Step 3: Run it**

```bash
node hello.js
```

You should see output like:
```
Hello, Bootcamp Student! Welcome to Node.js.
You are running Node.js version: v20.11.0
Current time: 1/15/2025, 10:30:00 AM
```

---

## Understanding npm

npm comes bundled with Node.js. It's the world's largest software registry with over 2 million packages.

Check it's working:

```bash
npm --version
```

We'll dive deeper into npm in [Section 4.2](04-02-npm-and-Package-Management).

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `node: command not found` | Restart terminal, or reinstall Node.js |
| `nvm: command not found` | Run the install script again, then restart terminal |
| Permission errors on macOS/Linux | Use nvm instead of direct install |
| Old version showing | Run `nvm use --lts` to switch |

---

## Summary

You now have:
- ✅ Node.js installed (lets you run JavaScript anywhere)
- ✅ npm installed (lets you install packages)
- ✅ Verified both are working

---

**Next:** [1.3 Installing VS Code →](01-03-Installing-VS-Code)
