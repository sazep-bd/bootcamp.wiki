# 1.4 Installing Git

## What is Git?

**Git** is a version control system. It tracks changes to your files over time, like an "undo history" for your entire project.

Think of it like a video game with save points — you can always go back to a previous save if something goes wrong.

> **Video:** [Git and GitHub for Beginners — Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk) — freeCodeCamp (1 hour, covers everything)

> **Video:** [Git Explained in 100 Seconds](https://www.youtube.com/watch?v=hwP7WQkmECE) — Fireship (quick concept overview)

> **Video:** [Git Branching and Merging — Visualized](https://www.youtube.com/watch?v=Q1kHG842HoI) — Fireship

**Why developers use Git:**
- Track every change you make
- Undo mistakes by going back to a previous version
- Work on new features without breaking existing code (branches)
- Collaborate with other developers
- Required for using GitHub/GitLab

---

## What is GitHub?

**GitHub** is a website that stores your Git projects online. It's like Google Drive, but specifically for code.

- **Git** = the tool on your computer
- **GitHub** = the website where you store/share your projects

---

## Installation

### macOS

Git usually comes pre-installed. Check:

```bash
git --version
```

If not installed, macOS will prompt you to install Xcode Command Line Tools. Accept it.

Or install via Homebrew:
```bash
brew install git
```

### Windows

Download from: https://git-scm.com/download/win

During installation:
- ✅ Select "Git Bash Here" (important!)
- ✅ Select "Use Visual Studio Code as Git's default editor"
- ✅ Select "Override the default branch name" → type `main`
- Accept other defaults

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

### Verify Installation

```bash
git --version
```

You should see something like `git version 2.43.0`.

---

## Initial Configuration

Tell Git who you are (this labels your changes):

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Set the default branch name to `main`:

```bash
git config --global init.defaultBranch main
```

Set VS Code as your Git editor:

```bash
git config --global core.editor "code --wait"
```

Verify your settings:

```bash
git config --list
```

---

## Create a GitHub Account

1. Go to https://github.com
2. Click "Sign up"
3. Choose a username (this will be your professional identity)
4. Use the same email you configured in Git
5. Complete the setup

---

## Connect Git to GitHub (SSH Key)

SSH keys let you push code to GitHub without entering your password every time.

### Step 1: Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

Press Enter for all prompts (accept default file location, no passphrase for now).

### Step 2: Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

### Step 3: Add Your Key

**macOS:**
```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

**Windows/Linux:**
```bash
ssh-add ~/.ssh/id_ed25519
```

### Step 4: Copy Your Public Key

**macOS:**
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Windows:**
```bash
clip < ~/.ssh/id_ed25519.pub
```

**Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
```
(Then manually copy the output)

### Step 5: Add to GitHub

1. Go to GitHub → Settings → SSH and GPG Keys
2. Click "New SSH Key"
3. Title: "My Computer" (or something descriptive)
4. Paste your key
5. Click "Add SSH key"

### Step 6: Test the Connection

```bash
ssh -T git@github.com
```

You should see: "Hi username! You've successfully authenticated..."

---

## Essential Git Commands

### Initialize a New Repository

```bash
mkdir my-project
cd my-project
git init
```

### Check Status

```bash
git status
```

Shows which files have changed, which are staged, etc.

### Stage Files (prepare for commit)

```bash
git add filename.txt      # Stage one file
git add .                 # Stage all changed files
```

### Commit (save a snapshot)

```bash
git commit -m "Describe what you changed"
```

### View History

```bash
git log                   # Full history
git log --oneline         # Compact history
```

### Create a Branch

```bash
git branch feature-name   # Create branch
git checkout feature-name # Switch to it
# Or both at once:
git checkout -b feature-name
```

### Merge a Branch

```bash
git checkout main         # Switch to main
git merge feature-name    # Merge feature into main
```

### Push to GitHub

```bash
git remote add origin git@github.com:username/repo-name.git
git push -u origin main
```

### Pull from GitHub

```bash
git pull origin main
```

---

## The Git Workflow

Here's the typical cycle you'll repeat hundreds of times:

```
1. Make changes to files
2. git add .              (stage changes)
3. git commit -m "message" (save snapshot)
4. git push               (upload to GitHub)
```

---

## Understanding .gitignore

Some files shouldn't be tracked by Git (passwords, large files, dependencies). Create a `.gitignore` file:

```bash
touch .gitignore
```

Common entries:

```
node_modules/
.env
.DS_Store
dist/
*.log
```

---

## Visual Git in VS Code

VS Code has built-in Git support:

1. Click the Source Control icon in the sidebar (or `Ctrl+Shift+G`)
2. You'll see changed files
3. Click `+` to stage files
4. Type a message and click the checkmark to commit
5. Click the `...` menu → Push to upload

With **GitLens** extension, you get even more: blame annotations, file history, etc.

---

## Practice Exercises

1. Create a new folder called `git-practice`
2. Initialize Git: `git init`
3. Create a file: `touch notes.txt`
4. Add some text to it
5. Stage it: `git add .`
6. Commit: `git commit -m "Add notes file"`
7. Make another change to the file
8. Check status: `git status`
9. Commit the change
10. View history: `git log --oneline`

---

## Summary

You now have:
- ✅ Git installed and configured
- ✅ GitHub account created
- ✅ SSH key connected
- ✅ Understand basic Git commands

---

**Next:** [1.5 Your First Project →](01-05-Your-First-Project)
