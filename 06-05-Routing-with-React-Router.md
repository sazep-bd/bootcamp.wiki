# 6.5 Routing with React Router

## Why Routing?

React is a Single-Page Application (SPA) — there's only one HTML page. Routing lets you show different components based on the URL, making it feel like multiple pages.

> **Video:** [React Router v6 Tutorial](https://www.youtube.com/watch?v=Ul3y1LXxzdU) — Web Dev Simplified

---

## Setup

```bash
npm install react-router-dom
```

---

## Basic Setup

**src/App.jsx:**

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./components/Layout";
import HomePage from "./pages/HomePage";
import PostsPage from "./pages/PostsPage";
import PostDetailPage from "./pages/PostDetailPage";
import LoginPage from "./pages/LoginPage";
import NotFoundPage from "./pages/NotFoundPage";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route element={<Layout />}>
          <Route path="/" element={<HomePage />} />
          <Route path="/posts" element={<PostsPage />} />
          <Route path="/posts/:id" element={<PostDetailPage />} />
          <Route path="/login" element={<LoginPage />} />
          <Route path="*" element={<NotFoundPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

---

## Layout Component

A shared layout with header/footer that wraps all pages:

**src/components/Layout.jsx:**

```jsx
import { Outlet, Link, NavLink } from "react-router-dom";

function Layout() {
  return (
    <div className="app">
      <header className="header">
        <Link to="/" className="logo">MyBlog</Link>
        <nav>
          <NavLink to="/" className={({ isActive }) => isActive ? "active" : ""}>
            Home
          </NavLink>
          <NavLink to="/posts" className={({ isActive }) => isActive ? "active" : ""}>
            Posts
          </NavLink>
          <NavLink to="/login" className={({ isActive }) => isActive ? "active" : ""}>
            Login
          </NavLink>
        </nav>
      </header>

      <main className="main">
        <Outlet /> {/* Child routes render here */}
      </main>

      <footer className="footer">
        <p>&copy; 2025 MyBlog</p>
      </footer>
    </div>
  );
}

export default Layout;
```

---

## Navigation

### Link Component (no page reload)

```jsx
import { Link } from "react-router-dom";

<Link to="/posts">View Posts</Link>
<Link to={`/posts/${post.id}`}>Read More</Link>
```

### Programmatic Navigation

```jsx
import { useNavigate } from "react-router-dom";

function LoginForm() {
  const navigate = useNavigate();

  const handleLogin = async () => {
    // ... login logic
    navigate("/posts");       // Redirect after login
    navigate(-1);             // Go back
    navigate("/", { replace: true }); // Replace history entry
  };
}
```

---

## URL Parameters

```jsx
import { useParams } from "react-router-dom";

function PostDetailPage() {
  const { id } = useParams(); // From /posts/:id

  // Fetch post with this id...
  return <h1>Post #{id}</h1>;
}
```

---

## Query Parameters

```jsx
import { useSearchParams } from "react-router-dom";

function PostsPage() {
  const [searchParams, setSearchParams] = useSearchParams();
  const page = Number(searchParams.get("page")) || 1;
  const search = searchParams.get("search") || "";

  const updateSearch = (query) => {
    setSearchParams({ search: query, page: "1" });
  };

  // URL: /posts?page=2&search=react
  return (
    <div>
      <input
        value={search}
        onChange={(e) => updateSearch(e.target.value)}
        placeholder="Search posts..."
      />
      <p>Page: {page}</p>
    </div>
  );
}
```

---

## Protected Routes

Redirect unauthenticated users to login:

**src/components/ProtectedRoute.jsx:**

```jsx
import { Navigate, useLocation } from "react-router-dom";

function ProtectedRoute({ children }) {
  const token = localStorage.getItem("token");
  const location = useLocation();

  if (!token) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

export default ProtectedRoute;
```

**Usage in App.jsx:**

```jsx
import ProtectedRoute from "./components/ProtectedRoute";
import DashboardPage from "./pages/DashboardPage";

<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <DashboardPage />
    </ProtectedRoute>
  }
/>
```

---

## Summary

- React Router enables SPA navigation without page reloads
- `<BrowserRouter>` wraps the app, `<Routes>` defines pages
- `<Link>` for navigation, `<NavLink>` for active styling
- `useParams()` for URL parameters (`:id`)
- `useSearchParams()` for query strings (`?page=2`)
- `useNavigate()` for programmatic redirect
- `<Outlet />` renders child routes inside layouts
- Protected routes redirect unauthenticated users

---

**Next:** [6.6 State Management with Zustand →](06-06-State-Management-with-Zustand)
