# 6.10 Project: Blog Frontend

## Overview

Build a React frontend that connects to the Blog API from Section 5. This project uses all Section 6 concepts: components, state, effects, routing, Zustand, and Tailwind CSS.

**Features:**
- View all posts with pagination
- Read individual posts with comments
- Register and login
- Create new posts (authenticated)
- Responsive design with Tailwind

---

## Setup

```bash
cd ~/projects/bootcamp/section-06-react/blog-frontend
npm install react-router-dom zustand
npm install -D tailwindcss @tailwindcss/vite
```

Configure Tailwind in `vite.config.js` and `src/index.css` as shown in 6.7.

Create the folder structure:

```bash
mkdir -p src/{components,pages,stores,hooks,lib}
```

---

## Key Files

**src/lib/api.js:**

```javascript
const API_BASE = import.meta.env.VITE_API_URL || "http://localhost:3000/api";

const getToken = () => localStorage.getItem("token");

async function request(path, options = {}) {
  const response = await fetch(`${API_BASE}${path}`, {
    headers: {
      "Content-Type": "application/json",
      ...(getToken() && { Authorization: `Bearer ${getToken()}` }),
      ...options.headers,
    },
    ...options,
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new Error(error.error?.message || `Request failed: ${response.status}`);
  }

  if (response.status === 204) return null;
  return response.json();
}

export const api = {
  get: (path) => request(path),
  post: (path, data) => request(path, { method: "POST", body: JSON.stringify(data) }),
  put: (path, data) => request(path, { method: "PUT", body: JSON.stringify(data) }),
  delete: (path) => request(path, { method: "DELETE" }),
};
```

**src/stores/authStore.js:**

```javascript
import { create } from "zustand";
import { api } from "../lib/api";

const useAuthStore = create((set) => ({
  user: null,
  token: localStorage.getItem("token"),
  isAuthenticated: !!localStorage.getItem("token"),

  login: async (email, password) => {
    const { data } = await api.post("/auth/login", { email, password });
    localStorage.setItem("token", data.token);
    set({ user: data.user, token: data.token, isAuthenticated: true });
  },

  register: async (name, email, password) => {
    const { data } = await api.post("/auth/register", { name, email, password });
    localStorage.setItem("token", data.token);
    set({ user: data.user, token: data.token, isAuthenticated: true });
  },

  logout: () => {
    localStorage.removeItem("token");
    set({ user: null, token: null, isAuthenticated: false });
  },

  fetchUser: async () => {
    try {
      const { data } = await api.get("/auth/me");
      set({ user: data });
    } catch {
      localStorage.removeItem("token");
      set({ user: null, token: null, isAuthenticated: false });
    }
  },
}));

export default useAuthStore;
```

---

## Page Components

**src/pages/PostsPage.jsx:**

```jsx
import { useState, useEffect } from "react";
import { Link } from "react-router-dom";
import { api } from "../lib/api";

function PostsPage() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        const { data } = await api.get("/posts?published=true");
        setPosts(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };
    fetchPosts();
  }, []);

  if (loading) return <div className="text-center py-12">Loading...</div>;
  if (error) return <div className="text-center py-12 text-red-600">{error}</div>;

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">Blog Posts</h1>
      <div className="grid gap-6">
        {posts.map((post) => (
          <Link key={post.id} to={`/posts/${post.id}`} className="block">
            <article className="bg-white rounded-lg shadow-sm border p-6 hover:shadow-md transition">
              <h2 className="text-xl font-semibold mb-2">{post.title}</h2>
              <p className="text-gray-600 mb-4">{post.content.slice(0, 150)}...</p>
              <div className="flex items-center text-sm text-gray-500">
                <span>By {post.author?.name}</span>
                <span className="mx-2">•</span>
                <span>{new Date(post.createdAt).toLocaleDateString()}</span>
              </div>
            </article>
          </Link>
        ))}
      </div>
    </div>
  );
}

export default PostsPage;
```

**src/pages/LoginPage.jsx:**

```jsx
import { useState } from "react";
import { useNavigate, Link } from "react-router-dom";
import useAuthStore from "../stores/authStore";

function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const login = useAuthStore((s) => s.login);
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError("");
    setLoading(true);
    try {
      await login(email, password);
      navigate("/");
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-md mx-auto px-4 py-16">
      <h1 className="text-2xl font-bold mb-6 text-center">Login</h1>
      {error && <p className="bg-red-50 text-red-600 p-3 rounded mb-4">{error}</p>}
      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">Email</label>
          <input type="email" value={email} onChange={(e) => setEmail(e.target.value)}
            className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-200 outline-none" required />
        </div>
        <div>
          <label className="block text-sm font-medium mb-1">Password</label>
          <input type="password" value={password} onChange={(e) => setPassword(e.target.value)}
            className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-200 outline-none" required />
        </div>
        <button type="submit" disabled={loading}
          className="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 disabled:opacity-50 transition">
          {loading ? "Logging in..." : "Login"}
        </button>
      </form>
      <p className="text-center mt-4 text-sm text-gray-600">
        No account? <Link to="/register" className="text-blue-600 hover:underline">Register</Link>
      </p>
    </div>
  );
}

export default LoginPage;
```

---

## Running the Full Stack

1. Start the Blog API (from Section 5):
   ```bash
   cd section-05-express/blog-api && npm run dev
   ```

2. Start the React frontend:
   ```bash
   cd section-06-react/blog-frontend && npm run dev
   ```

3. Create `.env` in the frontend:
   ```env
   VITE_API_URL=http://localhost:3000/api
   ```

---

## Section 6 Checklist ✅

- [ ] React project with Vite
- [ ] Components, props, composition
- [ ] useState for forms and local state
- [ ] useEffect for data fetching
- [ ] React Router for multi-page navigation
- [ ] Zustand for auth state
- [ ] Tailwind CSS for styling
- [ ] Connected frontend to backend API

---

**Next:** [7.1 Next.js Setup →](07-01-Next-js-Setup)
