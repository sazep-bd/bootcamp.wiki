# 6.8 State Management with Zustand

## When Do You Need Global State?

React's `useState` works great for local component state. But some data needs to be shared across many components:
- Authentication (user info, login status)
- Shopping cart
- Theme preferences
- Notifications

Passing this data through many levels of props ("prop drilling") gets messy. Global state management solves this.

> **Video:** [Zustand — Simple State Management for React](https://www.youtube.com/watch?v=KEc0LLQjyfQ) — Jack Herrington

---

## Why Zustand?

**Zustand** (German for "state") is a small, fast state management library. Compared to alternatives:

| Library | Pros | Cons |
|---------|------|------|
| **Zustand** | Simple, minimal boilerplate, performant | Less opinionated |
| Redux Toolkit | Powerful, great devtools | More boilerplate |
| Context API | Built into React | Re-renders all consumers |

Zustand is the best starting point — simple API, great performance.

---

## Setup

```bash
npm install zustand
```

---

## Creating a Store

**src/stores/authStore.js:**

```javascript
import { create } from "zustand";

const useAuthStore = create((set) => ({
  // State
  user: null,
  token: localStorage.getItem("token"),
  isAuthenticated: !!localStorage.getItem("token"),

  // Actions
  login: (user, token) => {
    localStorage.setItem("token", token);
    set({ user, token, isAuthenticated: true });
  },

  logout: () => {
    localStorage.removeItem("token");
    set({ user: null, token: null, isAuthenticated: false });
  },

  setUser: (user) => set({ user }),
}));

export default useAuthStore;
```

---

## Using the Store

```jsx
import useAuthStore from "../stores/authStore";

function Header() {
  const { user, isAuthenticated, logout } = useAuthStore();

  return (
    <header>
      {isAuthenticated ? (
        <>
          <span>Welcome, {user?.name}</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <a href="/login">Login</a>
      )}
    </header>
  );
}
```

```jsx
function LoginForm() {
  const login = useAuthStore((state) => state.login);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = async (e) => {
    e.preventDefault();
    const response = await api.post("/auth/login", { email, password });
    login(response.data.user, response.data.token);
    navigate("/");
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* ... form fields ... */}
    </form>
  );
}
```

---

## Post Store Example

**src/stores/postStore.js:**

```javascript
import { create } from "zustand";
import { api } from "../lib/api";

const usePostStore = create((set, get) => ({
  posts: [],
  currentPost: null,
  loading: false,
  error: null,
  pagination: { page: 1, limit: 10, total: 0, totalPages: 0 },

  fetchPosts: async (params = {}) => {
    set({ loading: true, error: null });
    try {
      const query = new URLSearchParams(params).toString();
      const response = await api.get(`/posts?${query}`);
      set({
        posts: response.data,
        pagination: response.pagination,
        loading: false,
      });
    } catch (error) {
      set({ error: error.message, loading: false });
    }
  },

  fetchPost: async (id) => {
    set({ loading: true, error: null });
    try {
      const response = await api.get(`/posts/${id}`);
      set({ currentPost: response.data, loading: false });
    } catch (error) {
      set({ error: error.message, loading: false });
    }
  },

  createPost: async (data) => {
    const response = await api.post("/posts", data);
    set((state) => ({ posts: [response.data, ...state.posts] }));
    return response.data;
  },

  deletePost: async (id) => {
    await api.delete(`/posts/${id}`);
    set((state) => ({
      posts: state.posts.filter((p) => p.id !== id),
    }));
  },
}));

export default usePostStore;
```

**Usage:**

```jsx
import { useEffect } from "react";
import usePostStore from "../stores/postStore";

function PostsPage() {
  const { posts, loading, error, pagination, fetchPosts } = usePostStore();

  useEffect(() => {
    fetchPosts({ page: 1, limit: 10 });
  }, [fetchPosts]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <div>
      {posts.map((post) => (
        <PostCard key={post.id} post={post} />
      ))}
      <Pagination
        current={pagination.page}
        total={pagination.totalPages}
        onChange={(page) => fetchPosts({ page })}
      />
    </div>
  );
}
```

---

## Selecting State (Performance)

Only subscribe to what you need — prevents unnecessary re-renders:

```jsx
// ✗ Re-renders when ANY store state changes
const store = useAuthStore();

// ✓ Only re-renders when `user` changes
const user = useAuthStore((state) => state.user);

// ✓ Multiple selections
const { user, isAuthenticated } = useAuthStore(
  (state) => ({ user: state.user, isAuthenticated: state.isAuthenticated })
);
```

---

## Summary

- Zustand provides simple global state management
- Create stores with `create()` — state + actions
- Components subscribe with the hook: `useStore()`
- Select only needed state to avoid unnecessary re-renders
- Great for auth, shared data, and cross-component communication

---

**Next:** [6.7 Styling with Tailwind CSS →](06-07-Styling-with-Tailwind-CSS)
