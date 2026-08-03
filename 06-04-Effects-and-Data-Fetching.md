# 6.5 Effects and Data Fetching

## What is useEffect?

`useEffect` lets you run code as a "side effect" — operations outside of rendering, like:
- Fetching data from an API
- Setting up subscriptions
- Manually changing the DOM
- Setting timers

> **Video:** [Learn useEffect in 13 Minutes](https://www.youtube.com/watch?v=0ZJgIjIuY7U) — Web Dev Simplified

> **Video:** [useEffect — The CORRECT Way](https://www.youtube.com/watch?v=MFj_S0Nof90) — Jack Herrington

> **Note:** `useEffect` is the most misunderstood React hook. The key mental model: effects synchronize your component with something external (an API, a timer, the document title). They are NOT lifecycle methods. Think "sync with X" not "run on mount."

---

## Basic useEffect

```jsx
import { useState, useEffect } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    // Cleanup function — runs when component unmounts
    return () => clearInterval(interval);
  }, []); // Empty array = run once on mount

  return <p>Timer: {seconds}s</p>;
}
```

### Dependency Array

```jsx
// Runs on EVERY render (usually wrong)
useEffect(() => { /* ... */ });

// Runs ONCE when component mounts
useEffect(() => { /* ... */ }, []);

// Runs when `userId` changes
useEffect(() => { /* ... */ }, [userId]);

// Runs when `query` OR `page` changes
useEffect(() => { /* ... */ }, [query, page]);
```

---

## Fetching Data

The most common use of useEffect:

```jsx
import { useState, useEffect } from "react";

function PostList() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        setLoading(true);
        const response = await fetch("http://localhost:3000/api/posts");
        if (!response.ok) throw new Error("Failed to fetch posts");
        const { data } = await response.json();
        setPosts(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p className="error">Error: {error}</p>;
  if (posts.length === 0) return <p>No posts found.</p>;

  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

---

## Fetching on Parameter Change

```jsx
function PostDetail({ postId }) {
  const [post, setPost] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchPost = async () => {
      setLoading(true);
      const response = await fetch(`http://localhost:3000/api/posts/${postId}`);
      const { data } = await response.json();
      setPost(data);
      setLoading(false);
    };

    fetchPost();
  }, [postId]); // Re-fetch when postId changes

  if (loading) return <p>Loading...</p>;
  if (!post) return <p>Post not found</p>;

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

---

## Custom Hook: useFetch

Extract data fetching into a reusable hook:

**src/hooks/useFetch.js:**

```jsx
import { useState, useEffect } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
      try {
        setLoading(true);
        setError(null);
        const response = await fetch(url, { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const json = await response.json();
        setData(json.data ?? json);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        setLoading(false);
      }
    };

    fetchData();

    return () => controller.abort(); // Cancel on cleanup
  }, [url]);

  return { data, loading, error };
}
```

**Usage:**

```jsx
import { useFetch } from "../hooks/useFetch";

function UserList() {
  const { data: users, loading, error } = useFetch("/api/users");

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## API Client

Create a centralized API client:

**src/lib/api.js:**

```javascript
const API_BASE = import.meta.env.VITE_API_URL || "http://localhost:3000/api";

const getToken = () => localStorage.getItem("token");

export const api = {
  async get(path) {
    const response = await fetch(`${API_BASE}${path}`, {
      headers: { Authorization: `Bearer ${getToken()}` },
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  },

  async post(path, data) {
    const response = await fetch(`${API_BASE}${path}`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${getToken()}`,
      },
      body: JSON.stringify(data),
    });
    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.error?.message || `HTTP ${response.status}`);
    }
    return response.json();
  },

  async delete(path) {
    const response = await fetch(`${API_BASE}${path}`, {
      method: "DELETE",
      headers: { Authorization: `Bearer ${getToken()}` },
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
  },
};
```

---

## Common useEffect Pitfalls

```jsx
// ✗ Infinite loop! Object/array dependencies
useEffect(() => {
  fetch("/api/data").then(r => r.json()).then(setData);
}, [{ page: 1 }]); // New object every render = infinite loop

// ✓ Use primitive values
useEffect(() => { /* ... */ }, [page, limit]);

// ✗ Missing dependency
const [userId, setUserId] = useState(1);
useEffect(() => {
  fetch(`/api/users/${userId}`); // uses userId but it's not in deps
}, []); // ESLint will warn you about this

// ✓ Include all used variables
useEffect(() => {
  fetch(`/api/users/${userId}`);
}, [userId]);
```

---

## Summary

- `useEffect` runs side effects (data fetching, timers, subscriptions)
- Dependency array controls when the effect re-runs
- Always handle loading, error, and empty states
- Extract reusable fetch logic into custom hooks
- Use AbortController to cancel requests on cleanup
- Create a centralized API client for consistency

---

**Next:** [6.5 Routing with React Router →](06-05-Routing-with-React-Router)
