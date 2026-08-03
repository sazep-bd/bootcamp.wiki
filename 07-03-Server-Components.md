# 7.3 Server Components

## Server vs Client Components

This is the most important concept in modern Next.js.

> **Video:** [Server Components — The Basics](https://www.youtube.com/watch?v=VIwWgV3Lc6s) — Theo (t3.gg)

> **Video:** [React Server Components Explained](https://www.youtube.com/watch?v=TQQPAU21ZUw) — Fireship

> **Note:** Server Components are a paradigm shift. Before Next.js 13, ALL React components ran in the browser. Now, the default is the server. The mental model: Server Components = static/data-fetching parts that don't need interactivity. Client Components = interactive parts that need browser APIs. Start server-side, opt into client only when necessary.

| | Server Components | Client Components |
|---|---|---|
| Where they run | On the server only | On the server AND in the browser |
| JavaScript sent to browser | None | Yes |
| Can access | Database, file system, env vars | Browser APIs, state, effects |
| Can use | `async/await` at top level | `useState`, `useEffect`, event handlers |
| Default in Next.js | ✅ Yes | Must opt-in with `"use client"` |

---

## Server Components (Default)

Every component in the `app/` directory is a Server Component by default:

```jsx
// src/app/posts/page.js — Server Component (no "use client")
import prisma from "@/lib/prisma";

export default async function PostsPage() {
  // This runs on the server — direct database access!
  const posts = await prisma.post.findMany({
    where: { published: true },
    orderBy: { createdAt: "desc" },
    include: { author: { select: { name: true } } },
  });

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">Blog Posts</h1>
      <div className="space-y-6">
        {posts.map((post) => (
          <article key={post.id} className="border rounded-lg p-6">
            <h2 className="text-xl font-semibold">{post.title}</h2>
            <p className="text-gray-600 mt-2">{post.content.slice(0, 200)}...</p>
            <p className="text-sm text-gray-400 mt-2">By {post.author.name}</p>
          </article>
        ))}
      </div>
    </div>
  );
}
```

**Benefits:**
- Zero JavaScript sent to the browser for this component
- Direct database access (no API layer needed)
- Secrets stay on the server
- Faster page loads

---

## Client Components

Add `"use client"` at the top when you need interactivity:

```jsx
"use client";

import { useState } from "react";

export default function LikeButton({ postId, initialLikes }) {
  const [likes, setLikes] = useState(initialLikes);
  const [liked, setLiked] = useState(false);

  const handleLike = async () => {
    setLiked(!liked);
    setLikes(prev => liked ? prev - 1 : prev + 1);
    // Call API to persist
    await fetch(`/api/posts/${postId}/like`, { method: "POST" });
  };

  return (
    <button
      onClick={handleLike}
      className={`px-3 py-1 rounded ${liked ? "bg-red-100 text-red-600" : "bg-gray-100"}`}
    >
      {liked ? "♥" : "♡"} {likes}
    </button>
  );
}
```

**Use Client Components when you need:**
- `useState`, `useEffect`, `useRef`
- Event handlers (`onClick`, `onChange`)
- Browser APIs (`localStorage`, `window`)
- Third-party libraries that use state/effects

---

## Mixing Server and Client Components

The pattern: Server Components fetch data, Client Components handle interactivity.

```jsx
// src/app/posts/[id]/page.js — SERVER Component
import prisma from "@/lib/prisma";
import LikeButton from "@/components/LikeButton";
import CommentForm from "@/components/CommentForm";

export default async function PostPage({ params }) {
  const { id } = await params;
  const post = await prisma.post.findUnique({
    where: { id: Number(id) },
    include: { author: true, comments: true },
  });

  return (
    <article className="max-w-3xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold">{post.title}</h1>
      <p className="text-gray-600">By {post.author.name}</p>
      <div className="prose mt-6">{post.content}</div>

      {/* Client Component nested inside Server Component */}
      <LikeButton postId={post.id} initialLikes={post.likes} />

      <h2 className="text-xl font-bold mt-8">Comments</h2>
      {post.comments.map(comment => (
        <p key={comment.id}>{comment.content}</p>
      ))}

      {/* Another Client Component */}
      <CommentForm postId={post.id} />
    </article>
  );
}
```

---

## Data Fetching Patterns

### Using Prisma Directly (Server Component)

```jsx
import prisma from "@/lib/prisma";

export default async function UsersPage() {
  const users = await prisma.user.findMany();
  return <UserList users={users} />;
}
```

### Using fetch with External API

```jsx
export default async function WeatherPage() {
  const res = await fetch("https://api.weather.com/current", {
    next: { revalidate: 3600 }, // Cache for 1 hour
  });
  const data = await res.json();

  return <WeatherDisplay data={data} />;
}
```

### Caching Options

```jsx
// Cache forever (default for GET)
fetch(url);

// Revalidate every 60 seconds
fetch(url, { next: { revalidate: 60 } });

// Never cache (always fresh)
fetch(url, { cache: "no-store" });
```

---

## When to Use What

| I need to... | Use |
|---|---|
| Display data from a database | Server Component |
| Handle a button click | Client Component |
| Show a form with validation | Client Component |
| Render a list from the DB | Server Component |
| Toggle dark mode | Client Component |
| Show user-specific content from DB | Server Component |
| Animate elements | Client Component |

**Rule of thumb:** Start with Server Components. Only add `"use client"` when you need interactivity.

---

## Summary

- Server Components are the default — no JS sent to browser
- Use `"use client"` only when you need state, effects, or event handlers
- Server Components can directly access databases and secrets
- Mix them: Server fetches data, Client handles interactivity
- This pattern gives you the best performance automatically

---

**Next:** [7.4 Server Actions →](07-04-Server-Actions)
