# 7.7 Project: Full Stack App

## Overview

Build a complete full-stack application with Next.js that combines everything from Section 7: App Router, Server/Client Components, Server Actions, API routes, and NextAuth.

**Features:**
- Public blog with posts list and detail pages
- User authentication (GitHub OAuth + credentials)
- Authenticated post creation and management
- Comments on posts
- Responsive Tailwind UI

---

## Architecture

```
┌─────────────────────────────────────────────┐
│                  Next.js App                  │
│                                              │
│  ┌────────────┐    ┌─────────────────────┐  │
│  │   Pages    │    │   Server Actions     │  │
│  │ (Server    │    │  - createPost        │  │
│  │ Components)│    │  - deletePost        │  │
│  │            │    │  - addComment        │  │
│  └────────────┘    └─────────────────────┘  │
│         │                    │               │
│         └──────────┬─────────┘               │
│                    │                         │
│          ┌─────────▼──────────┐             │
│          │      Prisma        │             │
│          │    (Database)      │             │
│          └────────────────────┘             │
└─────────────────────────────────────────────┘
```

---

## Project Structure

```
fullstack-app/
├── prisma/
│   └── schema.prisma
├── src/
│   ├── app/
│   │   ├── layout.js
│   │   ├── page.js              (/)
│   │   ├── login/page.js
│   │   ├── posts/
│   │   │   ├── page.js          (/posts)
│   │   │   ├── new/page.js      (/posts/new — protected)
│   │   │   └── [id]/page.js     (/posts/:id)
│   │   ├── dashboard/
│   │   │   ├── layout.js
│   │   │   └── page.js          (/dashboard — protected)
│   │   ├── api/
│   │   │   └── auth/[...nextauth]/route.js
│   │   ├── actions/
│   │   │   └── posts.js
│   │   ├── providers.js
│   │   └── globals.css
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── PostCard.jsx
│   │   ├── CommentForm.jsx
│   │   └── SignOutButton.jsx
│   └── lib/
│       ├── auth.js
│       └── prisma.js
├── .env
└── package.json
```

---

## Key Implementation: Posts Page

**src/app/posts/page.js:**

```jsx
import Link from "next/link";
import prisma from "@/lib/prisma";
import { auth } from "@/lib/auth";

export default async function PostsPage() {
  const session = await auth();
  const posts = await prisma.post.findMany({
    where: { published: true },
    orderBy: { createdAt: "desc" },
    include: {
      author: { select: { name: true } },
      _count: { select: { comments: true } },
    },
  });

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <div className="flex justify-between items-center mb-8">
        <h1 className="text-3xl font-bold">Blog Posts</h1>
        {session && (
          <Link href="/posts/new"
            className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
            New Post
          </Link>
        )}
      </div>

      <div className="space-y-6">
        {posts.map((post) => (
          <Link key={post.id} href={`/posts/${post.id}`} className="block group">
            <article className="bg-white rounded-lg border p-6 group-hover:shadow-md transition">
              <h2 className="text-xl font-semibold group-hover:text-blue-600 transition">
                {post.title}
              </h2>
              <p className="text-gray-600 mt-2">{post.content.slice(0, 200)}...</p>
              <div className="flex gap-4 mt-4 text-sm text-gray-500">
                <span>By {post.author.name}</span>
                <span>{post._count.comments} comments</span>
                <span>{new Date(post.createdAt).toLocaleDateString()}</span>
              </div>
            </article>
          </Link>
        ))}
      </div>
    </div>
  );
}
```

---

## Key Implementation: Server Actions

**src/app/actions/posts.js:**

```javascript
"use server";

import prisma from "@/lib/prisma";
import { auth } from "@/lib/auth";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData) {
  const session = await auth();
  if (!session) throw new Error("Unauthorized");

  const title = formData.get("title");
  const content = formData.get("content");

  if (!title || !content) {
    return { error: "Title and content are required" };
  }

  await prisma.post.create({
    data: {
      title,
      content,
      published: true,
      authorId: Number(session.user.id),
    },
  });

  revalidatePath("/posts");
  redirect("/posts");
}

export async function deletePost(postId) {
  const session = await auth();
  if (!session) throw new Error("Unauthorized");

  const post = await prisma.post.findUnique({ where: { id: postId } });
  if (post.authorId !== Number(session.user.id)) {
    throw new Error("Forbidden");
  }

  await prisma.post.delete({ where: { id: postId } });
  revalidatePath("/posts");
  redirect("/posts");
}

export async function addComment(formData) {
  const session = await auth();
  if (!session) throw new Error("Unauthorized");

  const postId = Number(formData.get("postId"));
  const content = formData.get("content");

  await prisma.comment.create({
    data: {
      content,
      postId,
      authorName: session.user.name,
    },
  });

  revalidatePath(`/posts/${postId}`);
}
```

---

## Running the Project

```bash
# Set up database
npx prisma migrate dev --name init
npx prisma db seed

# Start development
npm run dev
```

---

## Section 7 Checklist ✅

- [ ] Next.js project with App Router
- [ ] File-based routing with dynamic segments
- [ ] Nested layouts with loading/error states
- [ ] Server Components for data fetching
- [ ] Client Components for interactivity
- [ ] Server Actions for form submissions
- [ ] API Routes for external access
- [ ] Authentication with NextAuth
- [ ] Complete full-stack app with Prisma

---

**Next:** [8.1 Testing Fundamentals →](08-01-Testing-Fundamentals)
