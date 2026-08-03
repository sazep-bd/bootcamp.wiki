# 7.1 Next.js Setup

## What is Next.js?

**Next.js** is a React framework for building full-stack web applications. It adds features that plain React doesn't have:

> **Video:** [Next.js 14 Full Course for Beginners](https://www.youtube.com/watch?v=ZjAqacIC_3c) — Dave Gray

> **Video:** [Next.js in 100 Seconds](https://www.youtube.com/watch?v=Sklc_fQBmcs) — Fireship

- **File-based routing** — folders become URLs automatically
- **Server-side rendering (SSR)** — pages render on the server for better SEO and performance
- **Server Components** — components that run on the server (no JavaScript sent to browser)
- **API routes** — build your backend in the same project
- **Server Actions** — handle form submissions without API endpoints
- **Built-in optimizations** — images, fonts, scripts

**When to use Next.js vs plain React:**
- Plain React (Vite): SPAs, internal tools, apps behind auth
- Next.js: Public-facing websites, SEO matters, full-stack apps

---

## Create a Project

```bash
cd ~/projects/bootcamp
mkdir section-07-nextjs && cd section-07-nextjs
npx create-next-app@latest fullstack-app
```

When prompted, select:
- TypeScript: **No** (we'll add it in Section 9)
- ESLint: **Yes**
- Tailwind CSS: **Yes**
- `src/` directory: **Yes**
- App Router: **Yes**
- Import alias: **Yes** (default `@/*`)

```bash
cd fullstack-app
npm run dev
```

Open http://localhost:3000.

---

## Project Structure

```
fullstack-app/
├── src/
│   ├── app/                    (App Router — routes live here)
│   │   ├── layout.js          (root layout — wraps all pages)
│   │   ├── page.js            (home page — /)
│   │   ├── globals.css        (global styles)
│   │   ├── posts/
│   │   │   ├── page.js        (/posts)
│   │   │   └── [id]/
│   │   │       └── page.js    (/posts/123)
│   │   └── api/
│   │       └── health/
│   │           └── route.js   (API: GET /api/health)
│   ├── components/            (shared components)
│   └── lib/                   (utilities, db client)
├── public/                    (static files)
├── next.config.mjs
├── tailwind.config.js
├── package.json
└── jsconfig.json
```

---

## How Routing Works

In Next.js App Router, **folders define routes**:

| File Path | URL |
|-----------|-----|
| `src/app/page.js` | `/` |
| `src/app/about/page.js` | `/about` |
| `src/app/posts/page.js` | `/posts` |
| `src/app/posts/[id]/page.js` | `/posts/123` (dynamic) |
| `src/app/dashboard/settings/page.js` | `/dashboard/settings` |

**Special files:**
| File | Purpose |
|------|---------|
| `page.js` | The UI for a route |
| `layout.js` | Shared UI that wraps child routes |
| `loading.js` | Loading UI (shown while page loads) |
| `error.js` | Error UI (shown when something crashes) |
| `not-found.js` | 404 UI |
| `route.js` | API endpoint (no UI) |

---

## Your First Pages

**src/app/page.js** (Home):

```jsx
export default function HomePage() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-16">
      <h1 className="text-4xl font-bold mb-4">Welcome to My App</h1>
      <p className="text-gray-600 text-lg">
        A full-stack application built with Next.js.
      </p>
    </div>
  );
}
```

**src/app/about/page.js** (About):

```jsx
export default function AboutPage() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-16">
      <h1 className="text-3xl font-bold mb-4">About</h1>
      <p>This app was built during the Full Stack Bootcamp.</p>
    </div>
  );
}
```

Create the folder: `mkdir -p src/app/about` then add `page.js`.

Visit http://localhost:3000/about — it just works!

---

## Root Layout

**src/app/layout.js** wraps every page:

```jsx
import "./globals.css";
import Link from "next/link";

export const metadata = {
  title: "My Full Stack App",
  description: "Built with Next.js",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-gray-50">
        <header className="bg-white border-b">
          <nav className="max-w-4xl mx-auto px-4 h-16 flex items-center gap-6">
            <Link href="/" className="font-bold text-lg">MyApp</Link>
            <Link href="/posts" className="text-gray-600 hover:text-gray-900">Posts</Link>
            <Link href="/about" className="text-gray-600 hover:text-gray-900">About</Link>
          </nav>
        </header>
        <main>{children}</main>
      </body>
    </html>
  );
}
```

---

## Link Component

Use `<Link>` instead of `<a>` for client-side navigation (no full page reload):

```jsx
import Link from "next/link";

<Link href="/posts">View Posts</Link>
<Link href={`/posts/${post.id}`}>Read More</Link>
```

---

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Development server (http://localhost:3000) |
| `npm run build` | Production build |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |

---

## Summary

- Next.js is a full-stack React framework
- File-based routing: folders → URLs
- `layout.js` wraps pages, `page.js` is the page content
- Use `<Link>` for navigation
- Special files: `loading.js`, `error.js`, `not-found.js`
- Server Components are the default (we'll explore in 7.3)

---

**Next:** [7.2 Pages and Layouts →](07-02-Pages-and-Layouts)
