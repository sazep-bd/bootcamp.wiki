# 6.4b HTTP Client with Axios

## What is Axios?

**Axios** is a popular HTTP client library for making API requests. It's an alternative to the built-in `fetch` API that many professional teams prefer for larger applications.

> **Video:** [Axios Crash Course — HTTP Library](https://www.youtube.com/watch?v=6LyagkoRWYA) — Traversy Media

> **Video:** [Fetch vs Axios — Which Should You Use?](https://www.youtube.com/watch?v=vs8NPDnwPIc) — Web Dev Simplified

---

## Where Does It Come From?

Axios is a **third-party npm package** — it doesn't come built into JavaScript or the browser. You install it:

```bash
npm install axios
```

It was created in 2014 and has become the most popular HTTP library in the JavaScript ecosystem (over 100 million weekly downloads on npm).

---

## Fetch vs Axios — Comparison

| Feature | fetch (built-in) | axios (npm package) |
|---------|-----------------|-------------------|
| Installation | None needed | `npm install axios` |
| JSON parsing | Manual (`response.json()`) | Automatic |
| Error handling | Only rejects on network errors | Rejects on 4xx/5xx status codes |
| Request cancellation | AbortController (verbose) | Built-in `CancelToken` or AbortController |
| Interceptors | Not available | Built-in (add headers, logging, etc.) |
| Timeout | Not built-in | Built-in `timeout` option |
| Request progress | Not available | `onUploadProgress` / `onDownloadProgress` |
| Browser support | Modern browsers only | Wider support (includes polyfills) |

**When to use fetch:** Simple projects, no extra dependency needed, learning fundamentals.

**When to use axios:** Production apps, need interceptors (auth tokens), better error handling, upload progress.

---

## Basic Usage

### GET Request

```javascript
import axios from "axios";

// fetch version
const response = await fetch("https://jsonplaceholder.typicode.com/posts");
const data = await response.json(); // Manual JSON parsing

// axios version — cleaner
const { data } = await axios.get("https://jsonplaceholder.typicode.com/posts");
// JSON is parsed automatically, data is directly available
```

### POST Request

```javascript
// fetch version
const response = await fetch("/api/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Hello", content: "World" }),
});
const data = await response.json();

// axios version — simpler
const { data } = await axios.post("/api/posts", {
    title: "Hello",
    content: "World",
});
// Content-Type and JSON.stringify are automatic
```

### PUT and DELETE

```javascript
// Update
const { data } = await axios.put(`/api/posts/${id}`, updatedPost);

// Delete
await axios.delete(`/api/posts/${id}`);
```

---

## Error Handling

This is where Axios really shines over fetch:

```javascript
// fetch — does NOT throw on 404 or 500
const response = await fetch("/api/posts/999");
// response.ok is false, but no error thrown!
if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}

// axios — THROWS on 4xx and 5xx automatically
try {
    const { data } = await axios.get("/api/posts/999");
} catch (error) {
    if (error.response) {
        // Server responded with error status (4xx, 5xx)
        console.log(error.response.status); // 404
        console.log(error.response.data);   // Error body from server
    } else if (error.request) {
        // Request was made but no response (network error)
        console.log("Network error — server unreachable");
    } else {
        // Something else went wrong
        console.log(error.message);
    }
}
```

> **Note:** This is the #1 reason teams prefer Axios. With fetch, it's easy to forget the `response.ok` check and accidentally treat error responses as success. Axios makes errors impossible to ignore.

---

## Creating an API Client (Instance)

In production apps, create a configured Axios instance:

**src/lib/api.js:**

```javascript
import axios from "axios";

const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL || "http://localhost:3000/api",
    timeout: 10000, // 10 seconds
    headers: {
        "Content-Type": "application/json",
    },
});

// Request interceptor — attach auth token to every request
api.interceptors.request.use((config) => {
    const token = localStorage.getItem("token");
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Response interceptor — handle global errors
api.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            // Token expired — redirect to login
            localStorage.removeItem("token");
            window.location.href = "/login";
        }
        return Promise.reject(error);
    }
);

export default api;
```

**Usage:**

```javascript
import api from "../lib/api";

// No need to specify base URL or auth header every time
const { data } = await api.get("/posts");
const { data: newPost } = await api.post("/posts", { title, content });
await api.delete(`/posts/${id}`);
```

---

## Interceptors Explained

Interceptors run before every request or after every response — globally:

```
Request Interceptor → Actual Request → Server → Response Interceptor → Your Code
      (add token)                                   (handle 401)
```

**Common uses:**
- Add auth token to every request
- Log all requests for debugging
- Redirect on 401 (unauthorized)
- Show/hide global loading spinner
- Transform response data

> **Note:** Interceptors are one of the main reasons teams choose Axios over fetch. There's no built-in equivalent in the fetch API — you'd have to write a custom wrapper function.

---

## Using Axios in React

```jsx
import { useState, useEffect } from "react";
import api from "../lib/api";

function PostList() {
    const [posts, setPosts] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        const fetchPosts = async () => {
            try {
                const { data } = await api.get("/posts");
                setPosts(data.data); // { data: [...posts] }
            } catch (err) {
                setError(err.response?.data?.error?.message || err.message);
            } finally {
                setLoading(false);
            }
        };

        fetchPosts();
    }, []);

    if (loading) return <p>Loading...</p>;
    if (error) return <p className="text-red-600">Error: {error}</p>;

    return (
        <ul>
            {posts.map(post => <li key={post.id}>{post.title}</li>)}
        </ul>
    );
}
```

---

## Request Cancellation

Cancel requests when a component unmounts (prevents memory leaks):

```javascript
useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
        try {
            const { data } = await api.get("/posts", {
                signal: controller.signal,
            });
            setPosts(data);
        } catch (err) {
            if (!axios.isCancel(err)) {
                setError(err.message);
            }
        }
    };

    fetchData();

    return () => controller.abort(); // Cancel on unmount
}, []);
```

---

## Practice Exercises

1. **Setup:** Install axios and create an API client instance (`src/lib/api.js`) with a base URL of `https://jsonplaceholder.typicode.com`

2. **GET:** Fetch all users from `/users` and display them in a React component

3. **POST:** Create a form that submits a new post to `/posts` and shows the returned data

4. **Error handling:** Try fetching from a non-existent endpoint (`/invalid`) and display the error message to the user

5. **Interceptor:** Add a request interceptor that logs the method and URL of every request to the console

6. **Cancellation:** Create a search component that cancels the previous request when the user types a new character

---

## When to Use Which

| Situation | Recommendation |
|-----------|---------------|
| Learning/tutorials | `fetch` (no dependency) |
| Small personal project | `fetch` is fine |
| Production app with auth | Axios (interceptors) |
| File uploads with progress | Axios |
| Team project | Axios (consistent API, interceptors) |
| Next.js Server Components | `fetch` (better caching integration) |

---

## Summary

- Axios is a popular HTTP client installed via npm
- Automatic JSON parsing and proper error throwing on 4xx/5xx
- Instances let you configure baseURL, headers, and timeouts once
- Interceptors add global request/response behavior (auth tokens, error handling)
- Preferred by most production teams over raw fetch
- Use fetch for Next.js Server Components (better cache integration)

---

**Next:** [6.5 Routing with React Router →](06-05-Routing-with-React-Router)
