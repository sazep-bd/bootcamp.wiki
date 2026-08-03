# 7.2 Pages and Layouts

## Nested Layouts

Layouts wrap their child routes. They're great for shared UI like sidebars and sub-navigation:

```
src/app/
├── layout.js          ← Root layout (nav + footer)
├── page.js            ← /
├── dashboard/
│   ├── layout.js      ← Dashboard layout (sidebar)
│   ├── page.js        ← /dashboard
│   ├── analytics/
│   │   └── page.js    ← /dashboard/analytics
│   └── settings/
│       └── page.js    ← /dashboard/settings
```

**src/app/dashboard/layout.js:**

```jsx
import Link from "next/link";

export default function DashboardLayout({ children }) {
  return (
    <div className="flex min-h-screen">
      <aside className="w-64 bg-gray-900 text-white p-6">
        <h2 className="font-bold text-lg mb-6">Dashboard</h2>
        <nav className="space-y-2">
          <Link href="/dashboard" className="block py-2 px-3 rounded hover:bg-gray-800">
            Overview
          </Link>
          <Link href="/dashboard/analytics" className="block py-2 px-3 rounded hover:bg-gray-800">
            Analytics
          </Link>
          <Link href="/dashboard/settings" className="block py-2 px-3 rounded hover:bg-gray-800">
            Settings
          </Link>
        </nav>
      </aside>
      <div className="flex-1 p-8">{children}</div>
    </div>
  );
}
```

When you navigate between dashboard pages, only the content changes — the sidebar stays.

---

## Dynamic Routes

Use `[param]` folders for dynamic segments:

**src/app/posts/[id]/page.js:**

```jsx
export default async function PostPage({ params }) {
  const { id } = await params;

  return (
    <div className="max-w-3xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold">Post #{id}</h1>
      {/* Fetch and display post data */}
    </div>
  );
}
```

URL `/posts/42` → `params.id` = `"42"`

### Catch-All Routes

```
src/app/docs/[...slug]/page.js
```

Matches `/docs/getting-started`, `/docs/api/reference`, etc.

```jsx
export default async function DocsPage({ params }) {
  const { slug } = await params; // ["api", "reference"]
  return <p>Path: {slug.join("/")}</p>;
}
```

---

## Loading States

Create `loading.js` next to `page.js` for automatic loading UI:

**src/app/posts/loading.js:**

```jsx
export default function PostsLoading() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <div className="animate-pulse space-y-4">
        <div className="h-8 bg-gray-200 rounded w-1/3"></div>
        <div className="h-4 bg-gray-200 rounded w-full"></div>
        <div className="h-4 bg-gray-200 rounded w-2/3"></div>
        <div className="h-32 bg-gray-200 rounded"></div>
        <div className="h-32 bg-gray-200 rounded"></div>
      </div>
    </div>
  );
}
```

Next.js shows this automatically while `page.js` is loading data.

---

## Error Handling

**src/app/posts/error.js:**

```jsx
"use client"; // Error components must be Client Components

export default function PostsError({ error, reset }) {
  return (
    <div className="max-w-4xl mx-auto px-4 py-16 text-center">
      <h2 className="text-2xl font-bold text-red-600 mb-4">Something went wrong</h2>
      <p className="text-gray-600 mb-6">{error.message}</p>
      <button
        onClick={reset}
        className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        Try Again
      </button>
    </div>
  );
}
```

---

## Not Found Page

**src/app/not-found.js** (global 404):

```jsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="max-w-4xl mx-auto px-4 py-16 text-center">
      <h1 className="text-6xl font-bold text-gray-300 mb-4">404</h1>
      <h2 className="text-2xl font-semibold mb-4">Page Not Found</h2>
      <p className="text-gray-600 mb-6">The page you're looking for doesn't exist.</p>
      <Link href="/" className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
        Go Home
      </Link>
    </div>
  );
}
```

Trigger it programmatically:

```jsx
import { notFound } from "next/navigation";

export default async function PostPage({ params }) {
  const post = await getPost(params.id);
  if (!post) notFound(); // Shows not-found.js

  return <div>{/* ... */}</div>;
}
```

---

## Route Groups

Organize routes without affecting URLs using `(groupName)`:

```
src/app/
├── (marketing)/
│   ├── layout.js      ← Marketing layout (no sidebar)
│   ├── page.js        ← /
│   ├── about/page.js  ← /about
│   └── pricing/page.js ← /pricing
├── (app)/
│   ├── layout.js      ← App layout (with sidebar)
│   ├── dashboard/page.js ← /dashboard
│   └── settings/page.js  ← /settings
```

Parentheses are ignored in the URL. This lets you apply different layouts to different groups of pages.

---

## Metadata (SEO)

Set page titles and meta descriptions:

```jsx
// Static metadata
export const metadata = {
  title: "Blog Posts | MyApp",
  description: "Read our latest blog posts",
};

// Dynamic metadata (for dynamic routes)
export async function generateMetadata({ params }) {
  const post = await getPost(params.id);
  return {
    title: `${post.title} | MyApp`,
    description: post.excerpt,
  };
}
```

---

## Summary

- Layouts nest and persist across child routes
- `[param]` folders create dynamic routes
- `loading.js` shows automatic loading skeletons
- `error.js` catches errors gracefully
- `not-found.js` handles 404s
- Route groups `(name)` organize without affecting URLs
- Export `metadata` for SEO

---

**Next:** [7.3 Server Components →](07-03-Server-Components)
