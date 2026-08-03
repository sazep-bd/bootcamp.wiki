# 6.9 Styling with Tailwind CSS

## What is Tailwind CSS?

**Tailwind CSS** is a utility-first CSS framework. Instead of writing custom CSS, you compose styles using pre-built utility classes directly in your HTML/JSX.

> **Video:** [Tailwind CSS Tutorial for Beginners — Full Course](https://www.youtube.com/watch?v=lCxcTsOHrjo) — Dave Gray

> **Video:** [Tailwind in 100 Seconds](https://www.youtube.com/watch?v=mr15Xzb1Ook) — Fireship

```jsx
// Traditional CSS approach
<button className="submit-button">Submit</button>
// .submit-button { background: blue; color: white; padding: 8px 16px; border-radius: 4px; }

// Tailwind approach — styles right in the markup
<button className="bg-blue-600 text-white px-4 py-2 rounded">Submit</button>
```

---

## Setup with Vite

```bash
npm install -D tailwindcss @tailwindcss/vite
```

**vite.config.js:**

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

**src/index.css:**

```css
@import "tailwindcss";
```

That's it! Tailwind is ready to use.

---

## Core Concepts

### Spacing

```jsx
<div className="p-4">     {/* padding: 1rem */}
<div className="px-6">    {/* padding-left + right: 1.5rem */}
<div className="py-2">    {/* padding-top + bottom: 0.5rem */}
<div className="m-4">     {/* margin: 1rem */}
<div className="mt-8">    {/* margin-top: 2rem */}
<div className="space-y-4"> {/* gap between children */}
```

Scale: 0, 1 (0.25rem), 2 (0.5rem), 3 (0.75rem), 4 (1rem), 6 (1.5rem), 8 (2rem), 12 (3rem), 16 (4rem)...

### Colors

```jsx
<p className="text-gray-700">       {/* text color */}
<div className="bg-blue-500">      {/* background */}
<div className="border-red-300">   {/* border color */}
```

Colors: slate, gray, red, orange, yellow, green, blue, indigo, purple, pink
Shades: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950

### Typography

```jsx
<h1 className="text-3xl font-bold">       {/* size + weight */}
<p className="text-sm text-gray-600">     {/* small, gray */}
<p className="text-center leading-relaxed"> {/* alignment + line height */}
```

### Layout

```jsx
{/* Flexbox */}
<div className="flex items-center justify-between gap-4">
<div className="flex flex-col">

{/* Grid */}
<div className="grid grid-cols-3 gap-6">
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">

{/* Container */}
<div className="max-w-4xl mx-auto px-4">
```

### Borders & Rounded

```jsx
<div className="border border-gray-200 rounded-lg">
<div className="rounded-full">    {/* circle */}
<div className="shadow-md">       {/* box shadow */}
```

---

## Responsive Design

Prefix with breakpoint:

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
{/* 1 col mobile, 2 cols tablet, 3 cols desktop */}

<p className="text-sm md:text-base lg:text-lg">
{/* Font size scales up */}

<div className="hidden md:block">
{/* Hidden on mobile, visible on tablet+ */}
```

Breakpoints: `sm` (640px), `md` (768px), `lg` (1024px), `xl` (1280px), `2xl` (1536px)

---

## Hover, Focus, and State

```jsx
<button className="bg-blue-600 hover:bg-blue-700 active:bg-blue-800 transition">
  Click me
</button>

<input className="border border-gray-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-200 outline-none rounded px-3 py-2" />

<a className="text-blue-600 hover:underline">Link</a>

<div className="opacity-0 group-hover:opacity-100 transition">
  {/* Appears when parent with 'group' class is hovered */}
</div>
```

---

## Component Examples

### Button

```jsx
function Button({ children, variant = "primary", ...props }) {
  const variants = {
    primary: "bg-blue-600 hover:bg-blue-700 text-white",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-800",
    danger: "bg-red-600 hover:bg-red-700 text-white",
  };

  return (
    <button
      className={`px-4 py-2 rounded-lg font-medium transition ${variants[variant]}`}
      {...props}
    >
      {children}
    </button>
  );
}
```

### Card

```jsx
function PostCard({ post }) {
  return (
    <article className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden hover:shadow-md transition">
      <div className="p-6">
        <h3 className="text-lg font-semibold text-gray-900 mb-2">{post.title}</h3>
        <p className="text-gray-600 text-sm mb-4">{post.excerpt}</p>
        <div className="flex items-center justify-between">
          <span className="text-xs text-gray-500">{post.date}</span>
          <a href={`/posts/${post.id}`} className="text-blue-600 text-sm font-medium hover:underline">
            Read more
          </a>
        </div>
      </div>
    </article>
  );
}
```

### Form Input

```jsx
function Input({ label, error, ...props }) {
  return (
    <div className="space-y-1">
      {label && (
        <label className="block text-sm font-medium text-gray-700">{label}</label>
      )}
      <input
        className={`w-full px-3 py-2 border rounded-lg outline-none transition
          ${error
            ? "border-red-500 focus:ring-2 focus:ring-red-200"
            : "border-gray-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-200"
          }`}
        {...props}
      />
      {error && <p className="text-red-500 text-sm">{error}</p>}
    </div>
  );
}
```

---

## Dark Mode

```jsx
// Toggle with a class on <html>
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
  <h1 className="dark:text-white">Hello</h1>
</div>
```

---

## Summary

- Tailwind uses utility classes instead of custom CSS
- Responsive: prefix with `md:`, `lg:`, etc.
- States: `hover:`, `focus:`, `active:`, `dark:`
- Compose utilities for consistent, maintainable designs
- Great IntelliSense support with the VS Code extension

---

**Next:** [6.10 Project: Blog Frontend →](06-10-Project-Blog-Frontend)
