# 12.5 Advanced Tailwind CSS

## Beyond the Basics

Section 6.9 covered Tailwind fundamentals. This page covers what production teams use daily — custom themes, advanced patterns, component libraries, and performance optimization.

> **Video:** [Advanced Tailwind CSS — Full Course](https://www.youtube.com/watch?v=pfaSUYaSgRo) — Tailwind Labs

> **Video:** [Tailwind CSS Tips & Tricks — Pro Level](https://www.youtube.com/watch?v=aSlK3GhRuXA) — Fireship

---

## Custom Theme Configuration

**tailwind.config.js:**

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      // Custom colors (your brand)
      colors: {
        brand: {
          50: "#f0f7ff",
          100: "#e0effe",
          200: "#bae0fd",
          300: "#7cccfb",
          400: "#36b4f7",
          500: "#0c9ae8",  // Primary
          600: "#007bc6",
          700: "#0062a1",
          800: "#045385",
          900: "#09456e",
        },
        surface: {
          DEFAULT: "#ffffff",
          secondary: "#f8fafc",
          tertiary: "#f1f5f9",
        },
      },

      // Custom fonts
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
        mono: ["JetBrains Mono", "monospace"],
        display: ["Cal Sans", "Inter", "sans-serif"],
      },

      // Custom spacing
      spacing: {
        18: "4.5rem",
        88: "22rem",
        128: "32rem",
      },

      // Custom border radius
      borderRadius: {
        "4xl": "2rem",
      },

      // Custom animations
      animation: {
        "fade-in": "fadeIn 0.5s ease-out",
        "slide-up": "slideUp 0.3s ease-out",
        "spin-slow": "spin 3s linear infinite",
        "pulse-soft": "pulseSoft 2s ease-in-out infinite",
      },
      keyframes: {
        fadeIn: {
          "0%": { opacity: "0" },
          "100%": { opacity: "1" },
        },
        slideUp: {
          "0%": { transform: "translateY(10px)", opacity: "0" },
          "100%": { transform: "translateY(0)", opacity: "1" },
        },
        pulseSoft: {
          "0%, 100%": { opacity: "1" },
          "50%": { opacity: "0.7" },
        },
      },

      // Custom breakpoints
      screens: {
        xs: "475px",
        "3xl": "1800px",
      },
    },
  },
  plugins: [],
};
```

**Usage:**

```jsx
<div className="bg-brand-500 text-white font-display">
  <h1 className="animate-fade-in">Welcome</h1>
  <p className="text-brand-200">Built with a custom theme</p>
</div>
```

---

## @apply (Reusable Component Classes)

When utility classes get repetitive, extract them:

```css
/* src/index.css */
@import "tailwindcss";

@layer components {
  .btn {
    @apply px-4 py-2 rounded-lg font-medium transition-all duration-200;
  }

  .btn-primary {
    @apply btn bg-brand-500 text-white hover:bg-brand-600 active:bg-brand-700;
  }

  .btn-secondary {
    @apply btn bg-gray-100 text-gray-800 hover:bg-gray-200;
  }

  .btn-danger {
    @apply btn bg-red-600 text-white hover:bg-red-700;
  }

  .input {
    @apply w-full px-3 py-2 border border-gray-300 rounded-lg
           outline-none transition-colors
           focus:border-brand-500 focus:ring-2 focus:ring-brand-200;
  }

  .card {
    @apply bg-white rounded-xl border border-gray-100 shadow-sm
           hover:shadow-md transition-shadow;
  }
}
```

```jsx
<button className="btn-primary">Save</button>
<input className="input" placeholder="Email" />
<div className="card p-6">Content</div>
```

> **Note:** Use `@apply` sparingly. The Tailwind team recommends using it only for base components that repeat dozens of times. For most cases, just use utilities directly — that's the whole point of Tailwind.

---

## Group and Peer Modifiers

### Group (style children based on parent state)

```jsx
{/* When parent is hovered, children respond */}
<div className="group cursor-pointer rounded-lg p-4 hover:bg-gray-50">
  <h3 className="group-hover:text-brand-600 transition-colors">Post Title</h3>
  <p className="text-gray-500 group-hover:text-gray-700">Description...</p>
  <span className="opacity-0 group-hover:opacity-100 transition-opacity">→</span>
</div>
```

### Peer (style siblings based on sibling state)

```jsx
{/* Style label based on input state */}
<div>
  <input type="email" className="peer input" placeholder=" " />
  <label className="text-gray-400 peer-focus:text-brand-600 peer-valid:text-green-600">
    Email
  </label>
  <p className="hidden peer-invalid:block text-red-500 text-sm">
    Invalid email
  </p>
</div>
```

---

## Advanced Responsive Patterns

### Container Queries

Style based on the container width (not viewport):

```jsx
<div className="@container">
  <div className="flex flex-col @md:flex-row @lg:grid @lg:grid-cols-3 gap-4">
    <div className="@md:col-span-2">Main content</div>
    <div>Sidebar</div>
  </div>
</div>
```

### Responsive hiding/showing

```jsx
<nav className="hidden md:flex">Desktop nav</nav>
<button className="md:hidden">Mobile menu icon</button>

{/* Show different content at different sizes */}
<span className="sm:hidden">S</span>
<span className="hidden sm:inline md:hidden">Small+</span>
<span className="hidden md:inline">Full label</span>
```

---

## Animations and Transitions

```jsx
{/* Hover scale + shadow */}
<div className="transform hover:scale-105 hover:shadow-xl transition-all duration-300">
  Card content
</div>

{/* Staggered fade-in (with custom animation) */}
<div className="animate-fade-in [animation-delay:100ms]">First</div>
<div className="animate-fade-in [animation-delay:200ms]">Second</div>
<div className="animate-fade-in [animation-delay:300ms]">Third</div>

{/* Skeleton loading */}
<div className="animate-pulse space-y-3">
  <div className="h-4 bg-gray-200 rounded w-3/4"></div>
  <div className="h-4 bg-gray-200 rounded w-1/2"></div>
  <div className="h-8 bg-gray-200 rounded w-full"></div>
</div>

{/* Spin on load */}
<svg className="animate-spin h-5 w-5 text-brand-500" />
```

---

## Arbitrary Values and CSS Variables

When the design system doesn't have the exact value:

```jsx
{/* Arbitrary values with square brackets */}
<div className="w-[347px] h-[calc(100vh-64px)] bg-[#1da1f2] text-[13px]">
  Custom sizes
</div>

{/* CSS custom properties */}
<div className="bg-[var(--brand-color)] p-[var(--spacing-lg)]">
  Uses CSS variables
</div>

{/* Arbitrary variants */}
<div className="[&>*:first-child]:rounded-t-lg [&>*:last-child]:rounded-b-lg">
  Custom child selectors
</div>
```

---

## shadcn/ui (Industry-Standard Component Library)

**shadcn/ui** is the most popular Tailwind component library. It's not installed as a package — components are copied into your project (you own the code).

> **Video:** [shadcn/ui — Build Beautiful UIs Fast](https://www.youtube.com/watch?v=7MKEOfSP2s4) — Web Dev Cody

### Setup

```bash
npx shadcn@latest init
```

### Add components

```bash
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
npx shadcn@latest add toast
```

### Usage

```jsx
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardHeader, CardTitle, CardContent } from "@/components/ui/card";

function LoginCard() {
  return (
    <Card className="w-96">
      <CardHeader>
        <CardTitle>Login</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <Input placeholder="Email" type="email" />
        <Input placeholder="Password" type="password" />
        <Button className="w-full">Sign In</Button>
      </CardContent>
    </Card>
  );
}
```

### Why Teams Use shadcn/ui

- Components live in YOUR code (fully customizable)
- Built on Radix UI (accessible, keyboard-navigable)
- Tailwind-styled (matches your theme)
- Copy/paste — no dependency lock-in
- Used by Vercel, Cal.com, and many startups

---

## Headless UI (Unstyled Accessible Components)

For complex interactive components (modals, dropdowns, tabs) that need accessibility:

```bash
npm install @headlessui/react
```

```jsx
import { Dialog, DialogPanel, DialogTitle } from "@headlessui/react";

function Modal({ isOpen, onClose }) {
  return (
    <Dialog open={isOpen} onClose={onClose} className="relative z-50">
      <div className="fixed inset-0 bg-black/30" aria-hidden="true" />
      <div className="fixed inset-0 flex items-center justify-center p-4">
        <DialogPanel className="bg-white rounded-xl p-6 max-w-md w-full shadow-xl">
          <DialogTitle className="text-lg font-semibold">Confirm Delete</DialogTitle>
          <p className="mt-2 text-gray-600">This action cannot be undone.</p>
          <div className="mt-4 flex gap-3 justify-end">
            <button onClick={onClose} className="btn-secondary">Cancel</button>
            <button onClick={onClose} className="btn-danger">Delete</button>
          </div>
        </DialogPanel>
      </div>
    </Dialog>
  );
}
```

---

## Dark Mode

### Class-based (manual toggle)

```javascript
// tailwind.config.js
export default {
  darkMode: "class",
  // ...
};
```

```jsx
// Toggle dark class on <html>
document.documentElement.classList.toggle("dark");

// Components
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
  <h1 className="text-black dark:text-white">Title</h1>
  <p className="text-gray-600 dark:text-gray-400">Body text</p>
  <button className="bg-brand-500 dark:bg-brand-400">Action</button>
</div>
```

### System preference (automatic)

```javascript
// tailwind.config.js
export default {
  darkMode: "media", // Uses OS preference
};
```

---

## Performance: Production Build

Tailwind automatically tree-shakes unused classes in production. Ensure your `content` array covers all files:

```javascript
// tailwind.config.js
content: [
  "./index.html",
  "./src/**/*.{js,ts,jsx,tsx}",
  "./node_modules/@headlessui/react/**/*.js", // If using Headless UI
],
```

**Don't do:**
- Dynamic class names that Tailwind can't detect: `className={`text-${color}-500`}` ✗
- Instead use: `className={color === "red" ? "text-red-500" : "text-blue-500"}` ✓

---

## Tailwind + clsx (Conditional Classes)

```bash
npm install clsx
```

```jsx
import clsx from "clsx";

function Button({ variant, size, disabled, children }) {
  return (
    <button
      className={clsx(
        "rounded-lg font-medium transition",
        {
          "bg-brand-500 text-white hover:bg-brand-600": variant === "primary",
          "bg-gray-100 text-gray-800 hover:bg-gray-200": variant === "secondary",
          "bg-red-600 text-white hover:bg-red-700": variant === "danger",
        },
        {
          "px-3 py-1.5 text-sm": size === "sm",
          "px-4 py-2": size === "md",
          "px-6 py-3 text-lg": size === "lg",
        },
        disabled && "opacity-50 cursor-not-allowed"
      )}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

---

## Summary

- Custom theme in `tailwind.config.js` for brand colors, fonts, animations
- `@apply` extracts repetitive utility patterns into component classes
- Group/Peer modifiers style elements based on parent/sibling state
- Arbitrary values `[347px]` for one-off sizes
- **shadcn/ui** is the industry-standard component library (Tailwind + Radix)
- **Headless UI** for accessible interactive components
- `clsx` for conditional class logic
- Dark mode with `class` strategy for manual toggle
- Tailwind auto-purges unused CSS in production

---

**Next:** [14.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
