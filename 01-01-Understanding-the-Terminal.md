# 1.1 Understanding the Terminal

## What is the Terminal?

The terminal (also called command line, shell, or console) is a text-based way to talk to your computer. Instead of clicking icons and buttons, you type commands.

Think of it like texting your computer instead of pointing at things.

> **Video:** [Command Line Crash Course for Beginners](https://www.youtube.com/watch?v=uwAqEzhyjtw) — freeCodeCamp

> **Video:** [Terminal for Beginners — Mac & Linux](https://www.youtube.com/watch?v=jDINUSK7rXE) — Codevolution

**Why developers use it:**
- It's faster for many tasks
- Some tools only work in the terminal
- It gives you more control
- Automation becomes possible

---

## Opening the Terminal

### macOS
- Press `Cmd + Space`, type "Terminal", press Enter
- Or find it in Applications → Utilities → Terminal

### Windows
- Press `Win + R`, type `cmd`, press Enter (Command Prompt)
- Better option: Install **Windows Terminal** from the Microsoft Store
- Even better: Install **Git Bash** (we'll do this in Section 1.4)

### Linux
- Press `Ctrl + Alt + T`
- Or find "Terminal" in your applications menu

---

## Your First Commands

When you open the terminal, you'll see something like this:

```
username@computer ~ $
```

The `$` (or `%` on macOS) means it's ready for your command. Let's try some:

### See where you are

```bash
pwd
```

This prints your **current directory** (folder). You'll see something like:
```
/Users/yourname
```

### List files in the current folder

```bash
ls
```

This shows everything in your current folder. On Windows Command Prompt, use `dir` instead.

### Move into a folder

```bash
cd Documents
```

`cd` means "change directory". You just moved into the Documents folder.

### Go back up one folder

```bash
cd ..
```

The `..` means "parent folder" (one level up).

### Go to your home folder

```bash
cd ~
```

The `~` is a shortcut for your home folder.

### Create a new folder

```bash
mkdir my-projects
```

`mkdir` means "make directory".

### Create an empty file

```bash
touch hello.txt
```

On Windows Command Prompt, use `echo. > hello.txt` instead.

### Display file contents

```bash
cat hello.txt
```

### Delete a file

```bash
rm hello.txt
```

**Be careful with `rm`** — there's no recycle bin in the terminal!

### Delete a folder

```bash
rm -r my-folder
```

The `-r` means "recursive" (delete the folder and everything inside it).

---

## Key Concepts

### Paths

A **path** is the address of a file or folder:

- **Absolute path**: Full address from the root — `/Users/yourname/Documents/project`
- **Relative path**: Address from where you currently are — `./project` or just `project`

### Flags/Options

Commands often accept flags (options) that modify their behavior:

```bash
ls -l        # Long format (more details)
ls -a        # Show hidden files (starting with .)
ls -la       # Combine both flags
```

### Tab Completion

Start typing a file/folder name and press `Tab` — the terminal will auto-complete it. This saves time and avoids typos.

### Command History

Press the `Up Arrow` to scroll through previous commands. Press `Down Arrow` to go forward.

---

## Practice Exercises

Try these in order:

1. Open your terminal
2. Run `pwd` to see where you are
3. Run `ls` to see what's in your current folder
4. Create a folder: `mkdir bootcamp`
5. Move into it: `cd bootcamp`
6. Confirm you're there: `pwd`
7. Create a file: `touch readme.txt`
8. List the folder contents: `ls`
9. Go back up: `cd ..`
10. Delete the folder: `rm -r bootcamp`

If all of that worked, you're ready to move on!

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| "command not found" | Check spelling, make sure the program is installed |
| "permission denied" | You may need to prefix with `sudo` (macOS/Linux) |
| "no such file or directory" | Check your current location with `pwd` |
| Stuck in a running process | Press `Ctrl + C` to stop it |

---

## Quick Reference

| Command | What it does |
|---------|-------------|
| `pwd` | Print current directory |
| `ls` | List files |
| `cd folder` | Move into folder |
| `cd ..` | Go up one level |
| `cd ~` | Go to home folder |
| `mkdir name` | Create folder |
| `touch name` | Create file |
| `rm file` | Delete file |
| `rm -r folder` | Delete folder |
| `clear` | Clear the screen |
| `Ctrl + C` | Stop current process |

---

**Next:** [1.2 Installing Node.js →](01-02-Installing-Node-js)
