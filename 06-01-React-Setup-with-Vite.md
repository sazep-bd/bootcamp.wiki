# 6.1 React Setup with Vite

## What is React?

**React** is a JavaScript library for building user interfaces. Created by Meta (Facebook), it's the most popular frontend library in the world.

React lets you build UIs from small, reusable pieces called **components**. Instead of manipulating the DOM directly (like we did in Section 3), React manages it for you — you describe *what* the UI should look like, and React figures out *how* to update it efficiently.

> **Video:** [React in 100 Seconds](https://www.youtube.com/watch?v=Tn6-PIqc4UM) — Fireship

> **Video:** [Full React Tutorial for Beginners](https://www.youtube.com/watch?v=SqcY0GlETPk) — Programming with Mosh (1 hour companion)

---

## What is Vite?

**Vite** (French for "fast") is a build tool that makes developing React apps lightning fast:
- Instant dev server startup
- Hot Module Replacement (changes appear immediately)
- Optimized production builds
- Zero config needed

---

## Create a React Project

```bash
cd ~/projects/bootcamp
mkdir section-06-react && cd section-06-react
npm create vite@latest blog-frontend -- --template react
cd blog-frontend
npm install
```

Start the dev server:
```bash
npm run dev
```

Open http://localhost:5173 — you should see the Vite + React starter page.

---

## Project Structure

```
blog-frontend/
├── node_modules/
├── public/              (static files — served as-is)
│   └── vite.svg
├── src/
│   ├── assets/          (images, fonts imported by code)
│   ├── App.jsx          (root component)
│   ├── App.css          (root styles)
│   ├── main.jsx         (entry point — mounts React)
│   └── index.css        (global styles)
├── index.html           (the single HTML page)
├── package.json
├── vite.config.js
└── eslint.config.js
```

### Key Files

**index.html** — The single HTML page. React mounts into `<div id="root">`:
```html
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
```

**src/main.jsx** — Entry point that renders the React app:
```javascript
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

## Clean Up the Starter

Replace `src/App.jsx` with a clean starting point:

```jsx
function App() {
  return (
    <div>
      <h1>Blog Frontend</h1>
      <p>Welcome to my React app!</p>
    </div>
  );
}

export default App;
```

Replace `src/index.css` with a minimal reset:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  line-height: 1.6;
  color: #333;
}
```

Delete `src/App.css` and `src/assets/react.svg` (we won't need them).

---

## JSX: HTML in JavaScript

React uses **JSX** — a syntax extension that lets you write HTML-like code in JavaScript:

```jsx
// This is JSX (not HTML!)
const element = <h1>Hello, World!</h1>;

// JSX compiles to:
const element = React.createElement("h1", null, "Hello, World!");
```

### JSX Rules

```jsx
function App() {
  const name = "Alice";
  const isLoggedIn = true;

  return (
    // 1. Must return a single parent element
    <div>
      {/* 2. JavaScript expressions go in curly braces */}
      <h1>Hello, {name}!</h1>

      {/* 3. Use className instead of class */}
      <p className="intro">Welcome to React</p>

      {/* 4. Use htmlFor instead of for */}
      <label htmlFor="email">Email</label>

      {/* 5. Self-closing tags must end with /> */}
      <img src="photo.jpg" alt="Photo" />
      <input type="text" />

      {/* 6. Inline styles are objects */}
      <p style={{ color: "red", fontSize: "18px" }}>Styled text</p>

      {/* 7. Conditional rendering */}
      {isLoggedIn && <p>Welcome back!</p>}
      {isLoggedIn ? <p>Logged in</p> : <p>Please log in</p>}
    </div>
  );
}
```

---

## Organizing Components

Create a folder structure for components:

```bash
mkdir -p src/components src/pages src/hooks src/lib
```

```
src/
├── components/       (reusable UI pieces)
│   ├── Button.jsx
│   ├── Header.jsx
│   └── PostCard.jsx
├── pages/            (full page components)
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
│   └── PostPage.jsx
├── hooks/            (custom React hooks)
│   └── useAuth.js
├── lib/              (utilities, API client)
│   └── api.js
├── App.jsx
├── main.jsx
└── index.css
```

---

## Scripts

| Command | What it does |
|---------|-------------|
| `npm run dev` | Start development server (http://localhost:5173) |
| `npm run build` | Build for production (output in `dist/`) |
| `npm run preview` | Preview the production build locally |

---

## Summary

- React builds UIs from reusable components
- Vite provides instant dev server and fast builds
- JSX lets you write HTML-like syntax in JavaScript
- Use `{}` for JavaScript expressions in JSX
- `className` instead of `class`, `htmlFor` instead of `for`
- Organize code: `components/`, `pages/`, `hooks/`, `lib/`

---

**Next:** [6.2 Components and JSX →](06-02-Components-and-JSX)
