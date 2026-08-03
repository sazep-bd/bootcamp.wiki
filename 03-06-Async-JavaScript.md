# 3.6 Async JavaScript

## Why Async?

Some operations take time — fetching data from a server, reading files, waiting for a timer. JavaScript is single-threaded, so if it waited for each operation to finish, the page would freeze.

**Asynchronous** code lets JavaScript start an operation and continue running other code while waiting for the result.

> **Video:** [Asynchronous JavaScript Course (Callbacks, Promises, Async/Await)](https://www.youtube.com/watch?v=ZYb_ZU8LNxs) — freeCodeCamp (40 min, covers everything in this page)

> **Video:** [JavaScript Promises In 10 Minutes](https://www.youtube.com/watch?v=DHvZLI7Db8E) — Web Dev Simplified (quick concept overview)

---

## Callbacks (the old way)

```javascript
console.log("1. Start");

setTimeout(() => {
    console.log("2. This runs after 2 seconds");
}, 2000);

console.log("3. This runs immediately");

// Output order: 1, 3, 2
```

Callbacks get messy when nested (called "callback hell"):

```javascript
// Don't write code like this
getData((data) => {
    processData(data, (result) => {
        saveResult(result, (response) => {
            console.log("Done!");
        });
    });
});
```

---

## Promises

A Promise represents a value that will be available in the future:

```javascript
const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("It worked!");  // Fulfilled
    } else {
        reject("It failed!");   // Rejected
    }
});

// Use the promise
promise
    .then(result => console.log(result))   // "It worked!"
    .catch(error => console.error(error))
    .finally(() => console.log("Done"));   // Always runs
```

### Promise States

```
Pending  →  Fulfilled (resolved with a value)
         →  Rejected (failed with an error)
```

---

## Async/Await (modern — preferred)

`async/await` makes asynchronous code look like synchronous code:

```javascript
// Mark function as async
const fetchData = async () => {
    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
        const data = await response.json();
        console.log(data);
        return data;
    } catch (error) {
        console.error("Failed to fetch:", error.message);
    }
};

fetchData();
```

## Async/Await (modern — preferred)

`async/await` makes asynchronous code look like synchronous code:

```javascript
// Mark function as async
const fetchData = async () => {
    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
        const data = await response.json();
        console.log(data);
        return data;
    } catch (error) {
        console.error("Failed to fetch:", error.message);
    }
};

fetchData();
```

**Rules:**
- `await` can only be used inside an `async` function
- `await` pauses execution until the promise resolves
- Always wrap `await` in `try/catch` for error handling

> **Note:** Under the hood, `async/await` is just syntactic sugar over Promises. When you write `await fetch(...)`, JavaScript is still using a Promise — it just reads like straight-line code instead of `.then()` chains. The function returns a Promise regardless.

> **Video:** [Async Await in JavaScript — The EASY Way](https://www.youtube.com/watch?v=V_Kr9OSfDeU) — Web Dev Simplified (great visual explanation)

---

## The Fetch API

### What is Fetch?

`fetch` is a **built-in browser API** (and available in Node.js 18+) for making HTTP requests. It replaced the older `XMLHttpRequest` (XHR) which was clunky and callback-based.

**Where does it come from?**
- In the **browser**: it's a global function — always available, no install needed
- In **Node.js 18+**: also built-in globally
- In **older Node.js**: you'd need `node-fetch` package (no longer necessary)

**Alternatives to fetch:**
| Tool | Type | When to use |
|------|------|-------------|
| `fetch` | Built-in | Simple requests, no extra dependency |
| `axios` | npm package | Better error handling, interceptors, request cancellation |
| `ky` | npm package | Lighter than axios, modern fetch wrapper |

We'll cover **axios** in [Section 6 — HTTP Client with Axios](06-04b-HTTP-Client-with-Axios) for production React apps. For now, `fetch` teaches you the fundamentals.

> **Video:** [JavaScript Fetch API - A Complete Guide](https://www.youtube.com/watch?v=cuEtnrL9-H0) — Web Dev Simplified

### Free APIs Used in This Bootcamp

All code examples in this curriculum use real, free APIs you can hit right now:

| API | URL | What it provides |
|-----|-----|-----------------|
| **JSONPlaceholder** | `https://jsonplaceholder.typicode.com` | Fake posts, users, comments, todos |
| **REQ\|RES** | `https://reqres.in/api` | Fake users with avatars |
| **PokéAPI** | `https://pokeapi.co/api/v2` | Pokémon data (fun to play with) |
| **Open Meteo** | `https://api.open-meteo.com/v1/forecast` | Real weather data (no API key) |

These are all free, require no signup, and have no rate limits for learning.

### GET Request (retrieve data)

```javascript
const getUsers = async () => {
    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");

        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }

        const users = await response.json();
        console.log(users);
        return users;
    } catch (error) {
        console.error("Fetch failed:", error.message);
    }
};

getUsers();
```

### POST Request (send data)

```javascript
const createUser = async (userData) => {
    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
            },
            body: JSON.stringify(userData),
        });

        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }

        const newUser = await response.json();
        console.log("Created:", newUser);
        return newUser;
    } catch (error) {
        console.error("Create failed:", error.message);
    }
};

createUser({ name: "Alice", email: "alice@test.com" });
```

### Other HTTP Methods

```javascript
// PUT (update)
await fetch(`/api/users/${id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(updatedData),
});

// DELETE
await fetch(`/api/users/${id}`, {
    method: "DELETE",
});
```

---

## Loading States Pattern

When fetching data in the browser, handle three states:

```javascript
const loadUsers = async () => {
    const container = document.querySelector("#users");
    container.innerHTML = "<p>Loading...</p>";

    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");
        const users = await response.json();

        container.innerHTML = users
            .map(user => `<div class="user-card"><h3>${user.name}</h3><p>${user.email}</p></div>`)
            .join("");
    } catch (error) {
        container.innerHTML = `<p class="error">Failed to load users: ${error.message}</p>`;
    }
};

loadUsers();
```

---

## Promise.all (parallel requests)

Run multiple async operations at the same time:

> **Note:** `Promise.all` is crucial for performance. If you need data from 3 APIs that are independent of each other, running them in parallel takes only as long as the slowest one (instead of the sum of all three). Use `Promise.allSettled` if you want results even when some fail.

> **Video:** [Promise.all, allSettled, race, any — Explained](https://www.youtube.com/watch?v=HyKFMcIcRhY) — Beyond Fireship

```javascript
const fetchAll = async () => {
    try {
        const [users, posts, comments] = await Promise.all([
            fetch("/api/users").then(r => r.json()),
            fetch("/api/posts").then(r => r.json()),
            fetch("/api/comments").then(r => r.json()),
        ]);

        console.log(users, posts, comments);
    } catch (error) {
        console.error("One of the requests failed:", error);
    }
};
```

If any one fails, they all fail. Use `Promise.allSettled` if you want partial results.

---

## Timers

```javascript
// Run once after delay
const timerId = setTimeout(() => {
    console.log("Runs after 3 seconds");
}, 3000);

// Cancel it
clearTimeout(timerId);

// Run repeatedly
const intervalId = setInterval(() => {
    console.log("Runs every second");
}, 1000);

// Stop it
clearInterval(intervalId);
```

---

## Practice Exercises

```javascript
// 1. Fetch users from https://jsonplaceholder.typicode.com/users
//    and log their names

// 2. Fetch a specific post (id=1) from
//    https://jsonplaceholder.typicode.com/posts/1

// 3. Create a function that waits N seconds then returns a message
//    const wait = (seconds) => new Promise(...)

// 4. Fetch users AND posts in parallel using Promise.all

// 5. Build a small HTML page that fetches and displays users
//    with loading and error states
```

---

## Summary

- Async operations don't block the main thread
- Promises represent future values (resolve/reject)
- `async/await` is the modern, clean way to handle async code
- `fetch` makes HTTP requests (GET, POST, PUT, DELETE)
- Always check `response.ok` and use try/catch
- `Promise.all` runs multiple requests in parallel
- Handle loading, success, and error states in the UI

---

**Next:** [3.7 Project: Interactive Todo App →](03-07-Project-Interactive-Todo-App)
