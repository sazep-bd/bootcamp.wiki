# 3.7 Project: Interactive Todo App

## Overview

Build a fully functional Todo application using vanilla JavaScript. This project uses everything from Section 3: variables, control flow, functions, arrays/objects, DOM manipulation, and local storage for persistence.

**Features:**
- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- Filter by status (All, Active, Completed)
- Persist data in localStorage
- Show item count

---

## Setup

```bash
cd ~/projects/bootcamp/section-03-javascript
mkdir todo-app
cd todo-app
touch index.html styles.css app.js
code .
```

---

## Step 1: HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="app">
        <header class="app-header">
            <h1>Todo App</h1>
        </header>

        <form class="todo-form" id="todo-form">
            <input
                type="text"
                id="todo-input"
                placeholder="What needs to be done?"
                autocomplete="off"
                required
            >
            <button type="submit">Add</button>
        </form>

        <div class="filters">
            <button class="filter-btn active" data-filter="all">All</button>
            <button class="filter-btn" data-filter="active">Active</button>
            <button class="filter-btn" data-filter="completed">Completed</button>
        </div>

        <ul class="todo-list" id="todo-list"></ul>

        <footer class="app-footer" id="app-footer">
            <span id="todo-count">0 items left</span>
            <button id="clear-completed">Clear completed</button>
        </footer>
    </div>

    <script src="app.js"></script>
</body>
</html>
```

---

## Step 2: CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    background-color: #f5f5f5;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    padding: 40px 16px;
}

.app {
    width: 100%;
    max-width: 500px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
    overflow: hidden;
}

.app-header {
    padding: 24px;
    background: #2563eb;
    color: white;
    text-align: center;
}

.app-header h1 {
    font-size: 1.5rem;
    font-weight: 600;
}

.todo-form {
    display: flex;
    padding: 16px;
    gap: 8px;
    border-bottom: 1px solid #eee;
}

.todo-form input {
    flex: 1;
    padding: 12px 16px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 1rem;
    outline: none;
    transition: border-color 0.2s;
}

.todo-form input:focus {
    border-color: #2563eb;
}

.todo-form button {
    padding: 12px 24px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
}

.todo-form button:hover {
    background: #1d4ed8;
}

.filters {
    display: flex;
    gap: 8px;
    padding: 12px 16px;
    border-bottom: 1px solid #eee;
}

.filter-btn {
    padding: 6px 16px;
    border: 1px solid #ddd;
    border-radius: 20px;
    background: white;
    font-size: 0.875rem;
    cursor: pointer;
    transition: all 0.2s;
}

.filter-btn:hover {
    border-color: #2563eb;
    color: #2563eb;
}

.filter-btn.active {
    background: #2563eb;
    color: white;
    border-color: #2563eb;
}

.todo-list {
    list-style: none;
    max-height: 400px;
    overflow-y: auto;
}

.todo-item {
    display: flex;
    align-items: center;
    padding: 16px;
    gap: 12px;
    border-bottom: 1px solid #f0f0f0;
    transition: background 0.2s;
}

.todo-item:hover {
    background: #f8f9fa;
}

.todo-item input[type="checkbox"] {
    width: 20px;
    height: 20px;
    cursor: pointer;
    accent-color: #2563eb;
}

.todo-item .todo-text {
    flex: 1;
    font-size: 1rem;
    color: #333;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    color: #999;
}

.todo-item .delete-btn {
    background: none;
    border: none;
    color: #ccc;
    font-size: 1.25rem;
    cursor: pointer;
    padding: 4px 8px;
    border-radius: 4px;
    transition: all 0.2s;
}

.todo-item .delete-btn:hover {
    color: #ef4444;
    background: #fef2f2;
}

.app-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 16px;
    font-size: 0.875rem;
    color: #666;
}

#clear-completed {
    background: none;
    border: none;
    color: #666;
    cursor: pointer;
    font-size: 0.875rem;
}

#clear-completed:hover {
    color: #ef4444;
}
```

---

## Step 3: JavaScript

```javascript
// ===== State =====
let todos = JSON.parse(localStorage.getItem("todos")) || [];
let currentFilter = "all";

// ===== DOM Elements =====
const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const todoList = document.querySelector("#todo-list");
const todoCount = document.querySelector("#todo-count");
const clearCompletedBtn = document.querySelector("#clear-completed");
const filterBtns = document.querySelectorAll(".filter-btn");

// ===== Functions =====

const generateId = () => Date.now().toString(36) + Math.random().toString(36).slice(2);

const saveTodos = () => {
    localStorage.setItem("todos", JSON.stringify(todos));
};

const getFilteredTodos = () => {
    switch (currentFilter) {
        case "active":
            return todos.filter(todo => !todo.completed);
        case "completed":
            return todos.filter(todo => todo.completed);
        default:
            return todos;
    }
};

const updateCount = () => {
    const activeCount = todos.filter(todo => !todo.completed).length;
    todoCount.textContent = `${activeCount} item${activeCount !== 1 ? "s" : ""} left`;
};

const renderTodos = () => {
    const filtered = getFilteredTodos();

    todoList.innerHTML = filtered
        .map(todo => `
            <li class="todo-item ${todo.completed ? "completed" : ""}" data-id="${todo.id}">
                <input
                    type="checkbox"
                    ${todo.completed ? "checked" : ""}
                    aria-label="Mark as ${todo.completed ? "incomplete" : "complete"}"
                >
                <span class="todo-text">${todo.text}</span>
                <button class="delete-btn" aria-label="Delete todo">&times;</button>
            </li>
        `)
        .join("");

    updateCount();
};

const addTodo = (text) => {
    const newTodo = {
        id: generateId(),
        text: text.trim(),
        completed: false,
        createdAt: new Date().toISOString(),
    };

    todos.unshift(newTodo);
    saveTodos();
    renderTodos();
};

const toggleTodo = (id) => {
    todos = todos.map(todo =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
    );
    saveTodos();
    renderTodos();
};

const deleteTodo = (id) => {
    todos = todos.filter(todo => todo.id !== id);
    saveTodos();
    renderTodos();
};

const clearCompleted = () => {
    todos = todos.filter(todo => !todo.completed);
    saveTodos();
    renderTodos();
};

const setFilter = (filter) => {
    currentFilter = filter;
    filterBtns.forEach(btn => {
        btn.classList.toggle("active", btn.dataset.filter === filter);
    });
    renderTodos();
};

// ===== Event Listeners =====

// Add todo
form.addEventListener("submit", (e) => {
    e.preventDefault();
    const text = input.value.trim();
    if (text) {
        addTodo(text);
        input.value = "";
        input.focus();
    }
});

// Toggle and delete (event delegation)
todoList.addEventListener("click", (e) => {
    const todoItem = e.target.closest(".todo-item");
    if (!todoItem) return;

    const id = todoItem.dataset.id;

    if (e.target.type === "checkbox") {
        toggleTodo(id);
    }

    if (e.target.classList.contains("delete-btn")) {
        deleteTodo(id);
    }
});

// Filter buttons
filterBtns.forEach(btn => {
    btn.addEventListener("click", () => {
        setFilter(btn.dataset.filter);
    });
});

// Clear completed
clearCompletedBtn.addEventListener("click", clearCompleted);

// ===== Initialize =====
renderTodos();
```

---

## How It Works

### Data Flow

```
User Action → Update State (todos array) → Save to localStorage → Re-render DOM
```

### Key Concepts Used

| Concept | Where it's used |
|---------|----------------|
| Variables & const/let | State management |
| Arrays | `todos` array, `map`, `filter` |
| Objects | Each todo item |
| Functions | All logic separated into functions |
| Arrow functions | Event handlers, array methods |
| DOM manipulation | `querySelector`, `innerHTML`, `classList` |
| Events | `submit`, `click`, event delegation |
| Destructuring | Spread in `toggleTodo` |
| Template literals | Rendering HTML |
| JSON | localStorage serialization |
| Control flow | Switch in `getFilteredTodos` |

---

## Stretch Challenges

1. **Edit todos** — Double-click a todo to edit its text
2. **Drag and drop** — Reorder todos by dragging
3. **Due dates** — Add optional due dates with color indicators
4. **Categories** — Add tags/categories to todos
5. **Dark mode** — Toggle between light and dark themes
6. **Keyboard shortcuts** — `Enter` to add, `Escape` to cancel

---

## Section 3 Checklist ✅

You now understand:

- [ ] Variables, data types, and operators
- [ ] Control flow (if/else, loops, switch)
- [ ] Functions (arrow, higher-order, closures)
- [ ] Arrays and Objects (map, filter, reduce, destructuring)
- [ ] DOM manipulation (select, create, modify, events)
- [ ] Async JavaScript (promises, async/await, fetch)
- [ ] Built a complete interactive application

---

**Next:** [4.1 Node.js Basics →](04-01-Node-js-Basics)
