# 7.4 Server Actions

## What are Server Actions?

Server Actions are functions that run on the server but can be called from Client Components. They replace the need for API endpoints for form submissions and data mutations.

> **Video:** [Next.js Server Actions Explained](https://www.youtube.com/watch?v=RadgkoJrhu0) — Theo (t3.gg)

> **Note:** Server Actions blur the line between frontend and backend. You write a function marked with `"use server"`, and Next.js handles the network request automatically. Under the hood, it creates a POST endpoint and serializes the form data — you never see this. It's the modern replacement for writing manual `fetch` calls to API routes for mutations.

```
Traditional: Form → fetch("/api/posts") → API Route → Database
Server Actions: Form → Server Action → Database (simpler!)
```

---

## Creating a Server Action

### Inline in a Server Component

```jsx
// src/app/posts/new/page.js
import prisma from "@/lib/prisma";
import { redirect } from "next/navigation";

export default function NewPostPage() {
  async function createPost(formData) {
    "use server"; // This marks it as a Server Action

    const title = formData.get("title");
    const content = formData.get("content");

    await prisma.post.create({
      data: { title, content, published: true, authorId: 1 },
    });

    redirect("/posts"); // Redirect after success
  }

  return (
    <div className="max-w-2xl mx-auto px-4 py-8">
      <h1 className="text-2xl font-bold mb-6">Create New Post</h1>
      <form action={createPost} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">Title</label>
          <input name="title" required
            className="w-full px-3 py-2 border rounded-lg" />
        </div>
        <div>
          <label className="block text-sm font-medium mb-1">Content</label>
          <textarea name="content" rows={6} required
            className="w-full px-3 py-2 border rounded-lg" />
        </div>
        <button type="submit"
          className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
          Publish
        </button>
      </form>
    </div>
  );
}
```

### In a Separate File (reusable)

**src/app/actions/posts.js:**

```javascript
"use server";

import prisma from "@/lib/prisma";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData) {
  const title = formData.get("title");
  const content = formData.get("content");

  if (!title || !content) {
    return { error: "Title and content are required" };
  }

  await prisma.post.create({
    data: { title, content, published: true, authorId: 1 },
  });

  revalidatePath("/posts"); // Refresh the posts list
  redirect("/posts");
}

export async function deletePost(postId) {
  await prisma.post.delete({ where: { id: postId } });
  revalidatePath("/posts");
}

export async function togglePublished(postId) {
  const post = await prisma.post.findUnique({ where: { id: postId } });
  await prisma.post.update({
    where: { id: postId },
    data: { published: !post.published },
  });
  revalidatePath("/posts");
}
```

---

## Using Actions in Client Components

```jsx
"use client";

import { useState } from "react";
import { createPost } from "@/app/actions/posts";

export default function PostForm() {
  const [error, setError] = useState("");

  async function handleSubmit(formData) {
    const result = await createPost(formData);
    if (result?.error) {
      setError(result.error);
    }
  }

  return (
    <form action={handleSubmit} className="space-y-4">
      {error && <p className="text-red-600">{error}</p>}
      <input name="title" placeholder="Title" required className="w-full px-3 py-2 border rounded" />
      <textarea name="content" placeholder="Content" required className="w-full px-3 py-2 border rounded" />
      <SubmitButton />
    </form>
  );
}
```

### Pending State with useFormStatus

```jsx
"use client";

import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}
      className="bg-blue-600 text-white px-4 py-2 rounded disabled:opacity-50">
      {pending ? "Publishing..." : "Publish"}
    </button>
  );
}
```

---

## Delete with Server Action

```jsx
// Server Component
import { deletePost } from "@/app/actions/posts";

function DeleteButton({ postId }) {
  const deleteWithId = deletePost.bind(null, postId);

  return (
    <form action={deleteWithId}>
      <button type="submit" className="text-red-600 hover:underline">
        Delete
      </button>
    </form>
  );
}
```

---

## Revalidation

After a mutation, tell Next.js to refresh cached data:

```javascript
import { revalidatePath } from "next/cache";
import { revalidateTag } from "next/cache";

// Refresh a specific path
revalidatePath("/posts");

// Refresh all routes using a specific data tag
revalidateTag("posts");
```

---

## Summary

- Server Actions run on the server, called from forms or Client Components
- Mark with `"use server"` (inline or file-level)
- Use `formData.get()` to extract form values
- `redirect()` navigates after success
- `revalidatePath()` refreshes cached data
- `useFormStatus()` shows loading state
- No need for separate API routes for mutations

---

**Next:** [7.5 API Routes →](07-05-API-Routes)
