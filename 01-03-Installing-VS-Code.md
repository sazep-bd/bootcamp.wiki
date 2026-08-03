# 1.3 Installing VS Code

## What is VS Code?

**Visual Studio Code** (VS Code) is a free code editor made by Microsoft. It's the most popular editor for web development because:

> **Video:** [VS Code Tutorial for Beginners](https://www.youtube.com/watch?v=VqCgcpAypFQ) — freeCodeCamp

> **Video:** [25 VS Code Tips Every Developer Should Know](https://www.youtube.com/watch?v=ifTF3ags0XI) — Fireship

- It's free and open source
- Works on Windows, macOS, and Linux
- Has thousands of extensions
- Built-in terminal, Git integration, and debugger
- Excellent JavaScript/TypeScript support

---

## Installation

### Step 1: Download

Go to: https://code.visualstudio.com

Click the download button for your operating system.

### Step 2: Install

- **macOS**: Open the `.zip` file, drag VS Code to your Applications folder
- **Windows**: Run the `.exe` installer. Check "Add to PATH" during installation
- **Linux**: Use the `.deb` or `.rpm` package, or install via snap: `sudo snap install code --classic`

### Step 3: Launch VS Code

Open VS Code. You should see a Welcome tab.

### Step 4: Add to PATH (macOS only)

This lets you open VS Code from the terminal:

1. Open VS Code
2. Press `Cmd + Shift + P` (opens the Command Palette)
3. Type "shell command"
4. Select **"Shell Command: Install 'code' command in PATH"**

Now you can open files/folders from terminal:

```bash
code .           # Open current folder
code myfile.js   # Open a specific file
```

---

## Essential Extensions

Extensions add features to VS Code. Install these by clicking the Extensions icon in the sidebar (or `Ctrl+Shift+X` / `Cmd+Shift+X`), then searching by name.

### Must-Have Extensions

| Extension | What it does |
|-----------|-------------|
| **ESLint** | Finds and fixes JavaScript problems |
| **Prettier - Code formatter** | Auto-formats your code |
| **GitLens** | Supercharges Git integration |
| **Auto Rename Tag** | Renames matching HTML/JSX tags |
| **Path Intellisense** | Auto-completes file paths |

### Recommended Extensions

| Extension | What it does |
|-----------|-------------|
| **Error Lens** | Shows errors inline (right on the problem line) |
| **Thunder Client** | Test APIs directly from VS Code |
| **indent-rainbow** | Colorizes indentation |
| **Material Icon Theme** | Better file icons |
| **Code Spell Checker** | Catches typos in your code |
| **Tailwind CSS IntelliSense** | Auto-complete for Tailwind (needed later) |
| **Prisma** | Syntax highlighting for Prisma schema (needed later) |

---

## Key Settings to Configure

Open Settings: `Ctrl + ,` (or `Cmd + ,` on macOS)

Click the **Open Settings (JSON)** icon (top right, looks like a file with an arrow) and add:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": true,
  "files.autoSave": "onFocusChange",
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  }
}
```

**What these do:**
- `formatOnSave` — Prettier formats your code every time you save
- `tabSize: 2` — Uses 2 spaces for indentation (industry standard for JS)
- `wordWrap` — Long lines wrap instead of scrolling
- `minimap.enabled: false` — Removes the small code preview on the right
- `bracketPairColorization` — Colors matching brackets
- `autoSave` — Saves files when you click away

---

## VS Code Basics

### The Interface

```
┌─────────────────────────────────────────────────┐
│  Menu Bar                                        │
├────────┬────────────────────────────────────────┤
│        │                                        │
│ Side   │          Editor Area                   │
│ Bar    │                                        │
│        │                                        │
│        │                                        │
├────────┴────────────────────────────────────────┤
│  Panel (Terminal, Problems, Output)              │
├─────────────────────────────────────────────────┤
│  Status Bar                                     │
└─────────────────────────────────────────────────┘
```

### Essential Keyboard Shortcuts

| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Quick File Open | `Ctrl + P` | `Cmd + P` |
| Toggle Terminal | `` Ctrl + ` `` | `` Cmd + ` `` |
| Toggle Sidebar | `Ctrl + B` | `Cmd + B` |
| Find in File | `Ctrl + F` | `Cmd + F` |
| Find in Project | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| Save | `Ctrl + S` | `Cmd + S` |
| Multi-cursor | `Alt + Click` | `Option + Click` |
| Duplicate Line | `Shift + Alt + Down` | `Shift + Option + Down` |
| Move Line | `Alt + Up/Down` | `Option + Up/Down` |
| Comment Line | `Ctrl + /` | `Cmd + /` |

### The Integrated Terminal

VS Code has a built-in terminal — no need to switch between apps!

- Open it: `` Ctrl + ` `` (backtick) or `Cmd + ` `
- Create new terminal: `Ctrl + Shift + ` ` or the `+` button
- Split terminal: Click the split icon
- Switch terminals: Use the dropdown

---

## Practice: Your First Edit

1. Open terminal in VS Code (`` Ctrl + ` ``)
2. Create a test folder and file:
   ```bash
   mkdir ~/vs-code-test
   cd ~/vs-code-test
   touch index.html
   ```
3. Open the folder in VS Code:
   ```bash
   code .
   ```
4. Click on `index.html` in the sidebar
5. Type `!` and press `Tab` — VS Code auto-generates an HTML template (Emmet)
6. Save with `Ctrl + S` (or `Cmd + S`)

---

## Summary

You now have:
- ✅ VS Code installed and configured
- ✅ Essential extensions installed
- ✅ Editor settings optimized for web development
- ✅ Know the key shortcuts

---

**Next:** [1.4 Installing Git →](01-04-Installing-Git)
