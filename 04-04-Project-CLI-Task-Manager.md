# 4.4 Project: CLI Task Manager

## Overview

Build a command-line task manager that stores tasks in a JSON file. This project uses Node.js file system operations, modules, and process arguments.

**Features:**
- Add tasks
- List tasks (all, pending, done)
- Mark tasks as complete
- Delete tasks
- Data persists in a JSON file

---

## Setup

```bash
cd ~/projects/bootcamp/section-04-nodejs
mkdir cli-task-manager
cd cli-task-manager
npm init -y
touch index.js tasks.js storage.js
```

Add `"type": "module"` to `package.json` and add a script:

```json
{
  "name": "cli-task-manager",
  "type": "module",
  "scripts": {
    "task": "node index.js"
  }
}
```

---

## Step 1: Storage Module

**storage.js** — Handles reading/writing the JSON file:

```javascript
import { readFile, writeFile } from "fs/promises";
import { existsSync } from "fs";

const DATA_FILE = "./data.json";

export const loadTasks = async () => {
    if (!existsSync(DATA_FILE)) {
        return [];
    }

    const raw = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(raw);
};

export const saveTasks = async (tasks) => {
    await writeFile(DATA_FILE, JSON.stringify(tasks, null, 2));
};
```

---

## Step 2: Task Logic Module

**tasks.js** — Business logic for task operations:

```javascript
import { loadTasks, saveTasks } from "./storage.js";

export const addTask = async (description) => {
    const tasks = await loadTasks();

    const newTask = {
        id: tasks.length > 0 ? Math.max(...tasks.map(t => t.id)) + 1 : 1,
        description,
        completed: false,
        createdAt: new Date().toISOString(),
    };

    tasks.push(newTask);
    await saveTasks(tasks);

    return newTask;
};

export const listTasks = async (filter = "all") => {
    const tasks = await loadTasks();

    switch (filter) {
        case "done":
            return tasks.filter(t => t.completed);
        case "pending":
            return tasks.filter(t => !t.completed);
        default:
            return tasks;
    }
};

export const completeTask = async (id) => {
    const tasks = await loadTasks();
    const task = tasks.find(t => t.id === id);

    if (!task) {
        return null;
    }

    task.completed = true;
    task.completedAt = new Date().toISOString();
    await saveTasks(tasks);

    return task;
};

export const deleteTask = async (id) => {
    const tasks = await loadTasks();
    const index = tasks.findIndex(t => t.id === id);

    if (index === -1) {
        return null;
    }

    const [deleted] = tasks.splice(index, 1);
    await saveTasks(tasks);

    return deleted;
};
```

---

## Step 3: CLI Entry Point

**index.js** — Parses commands and calls task functions:

```javascript
import { addTask, listTasks, completeTask, deleteTask } from "./tasks.js";

const [command, ...args] = process.argv.slice(2);

const formatTask = (task) => {
    const status = task.completed ? "✓" : "○";
    return `  ${status} [${task.id}] ${task.description}`;
};

const run = async () => {
    switch (command) {
        case "add": {
            const description = args.join(" ");
            if (!description) {
                console.log("Usage: node index.js add <description>");
                process.exit(1);
            }
            const task = await addTask(description);
            console.log(`Added: "${task.description}" (ID: ${task.id})`);
            break;
        }

        case "list": {
            const filter = args[0] || "all";
            const tasks = await listTasks(filter);

            if (tasks.length === 0) {
                console.log(`No ${filter === "all" ? "" : filter + " "}tasks found.`);
            } else {
                console.log(`\n Tasks (${filter}):\n`);
                tasks.forEach(task => console.log(formatTask(task)));
                console.log(`\n Total: ${tasks.length}\n`);
            }
            break;
        }

        case "done": {
            const id = parseInt(args[0]);
            if (isNaN(id)) {
                console.log("Usage: node index.js done <id>");
                process.exit(1);
            }
            const task = await completeTask(id);
            if (task) {
                console.log(`Completed: "${task.description}"`);
            } else {
                console.log(`Task #${id} not found.`);
            }
            break;
        }

        case "delete": {
            const id = parseInt(args[0]);
            if (isNaN(id)) {
                console.log("Usage: node index.js delete <id>");
                process.exit(1);
            }
            const task = await deleteTask(id);
            if (task) {
                console.log(`Deleted: "${task.description}"`);
            } else {
                console.log(`Task #${id} not found.`);
            }
            break;
        }

        case "help":
        default:
            console.log(`
CLI Task Manager

Usage:
  node index.js add <description>   Add a new task
  node index.js list [all|pending|done]  List tasks
  node index.js done <id>           Mark task as complete
  node index.js delete <id>         Delete a task
  node index.js help                Show this help
            `);
    }
};

run();
```

---

## Step 4: Try It Out

```bash
# Add tasks
node index.js add Buy groceries
node index.js add Learn Node.js
node index.js add Build a project

# List all tasks
node index.js list

# Complete a task
node index.js done 1

# List only pending
node index.js list pending

# List only completed
node index.js list done

# Delete a task
node index.js delete 2

# View help
node index.js help
```

**Using npm script:**
```bash
npm run task -- add "New task from npm script"
npm run task -- list
```

---

## How the Data Looks

After using the app, `data.json` contains:

```json
[
  {
    "id": 1,
    "description": "Buy groceries",
    "completed": true,
    "createdAt": "2025-01-15T10:30:00.000Z",
    "completedAt": "2025-01-15T11:00:00.000Z"
  },
  {
    "id": 3,
    "description": "Build a project",
    "completed": false,
    "createdAt": "2025-01-15T10:30:05.000Z"
  }
]
```

---

## Key Concepts Practiced

| Concept | Where it's used |
|---------|----------------|
| ES Modules | import/export between files |
| File System | Reading/writing JSON data |
| process.argv | Parsing CLI arguments |
| Async/await | All file operations |
| Arrays | map, filter, find, splice |
| Objects | Task data structure |
| Switch statements | Command routing |
| Error handling | Missing args, not found |

---

## Stretch Challenges

1. **Priority levels** — Add priority (low, medium, high) with colored output
2. **Due dates** — Add optional due dates, show overdue items
3. **Search** — `node index.js search <keyword>` to filter by description
4. **Export** — `node index.js export` to generate a markdown report
5. **Undo** — Keep a history stack and add an `undo` command

---

## Section 4 Checklist ✅

You now understand:

- [ ] Node.js module system (ES Modules)
- [ ] Built-in modules (fs, path, os)
- [ ] npm package management
- [ ] package.json and scripts
- [ ] Environment variables and .env
- [ ] Building CLI applications

---

**Next:** [5.1 Express.js Setup →](05-01-Express-js-Setup)
