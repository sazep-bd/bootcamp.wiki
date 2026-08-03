# 7.5 API Routes

## When to Use API Routes

Server Actions handle most mutations, but you still need API routes for:
- External API consumption (mobile apps, third-party integrations)
- Webhooks (Stripe, GitHub, etc.)
- Long-running operations
- When you need fine-grained HTTP control

---

## Route Handlers

Create API endpoints with `route.js` files:

**src/app/api/health/route.js:**

```javascript
export async function GET() {
  return Response.json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
}
```

Visit http://localhost:3000/api/health.

---

## CRUD Example

**src/app/api/posts/route.js:**

```javascript
import prisma from "@/lib/prisma";
import { NextResponse } from "next/server";

// GET /api/posts
export async function GET(request) {
  const { searchParams } = new URL(request.url);
  const page = Number(searchParams.get("page")) || 1;
  const limit = Number(searchParams.get("limit")) || 10;
  const skip = (page - 1) * limit;

  const [posts, total] = await Promise.all([
    prisma.post.findMany({
      where: { published: true },
      skip,
      take: limit,
      orderBy: { createdAt: "desc" },
      include: { author: { select: { id: true, name: true } } },
    }),
    prisma.post.count({ where: { published: true } }),
  ]);

  return NextResponse.json({
    data: posts,
    pagination: { page, limit, total, totalPages: Math.ceil(total / limit) },
  });
}

// POST /api/posts
export async function POST(request) {
  try {
    const body = await request.json();
    const { title, content, authorId } = body;

    if (!title || !content) {
      return NextResponse.json(
        { error: { message: "Title and content are required" } },
        { status: 400 }
      );
    }

    const post = await prisma.post.create({
      data: { title, content, published: true, authorId },
    });

    return NextResponse.json({ data: post }, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: { message: "Failed to create post" } },
      { status: 500 }
    );
  }
}
```

**src/app/api/posts/[id]/route.js:**

```javascript
import prisma from "@/lib/prisma";
import { NextResponse } from "next/server";

// GET /api/posts/:id
export async function GET(request, { params }) {
  const { id } = await params;
  const post = await prisma.post.findUnique({
    where: { id: Number(id) },
    include: { author: true, comments: true },
  });

  if (!post) {
    return NextResponse.json({ error: { message: "Not found" } }, { status: 404 });
  }

  return NextResponse.json({ data: post });
}

// DELETE /api/posts/:id
export async function DELETE(request, { params }) {
  const { id } = await params;
  await prisma.post.delete({ where: { id: Number(id) } });
  return new Response(null, { status: 204 });
}
```

---

## Middleware

**src/middleware.js** (in the `src/` root):

```javascript
import { NextResponse } from "next/server";

export function middleware(request) {
  // Protect dashboard routes
  if (request.nextUrl.pathname.startsWith("/dashboard")) {
    const token = request.cookies.get("token")?.value;
    if (!token) {
      return NextResponse.redirect(new URL("/login", request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

---

## Request and Response

```javascript
export async function POST(request) {
  // Read body
  const body = await request.json();

  // Read headers
  const authHeader = request.headers.get("authorization");

  // Read cookies
  const token = request.cookies.get("token")?.value;

  // Read search params
  const { searchParams } = new URL(request.url);
  const page = searchParams.get("page");

  // Response with headers
  return NextResponse.json(
    { data: "hello" },
    {
      status: 200,
      headers: { "X-Custom-Header": "value" },
    }
  );
}
```

---

## Summary

- Route handlers use `GET`, `POST`, `PUT`, `DELETE` exports in `route.js`
- Use `NextResponse.json()` for JSON responses
- Access params via the second argument `{ params }`
- Query params from `new URL(request.url).searchParams`
- Middleware in `src/middleware.js` for auth, redirects
- Prefer Server Actions for internal mutations; use API routes for external access

---

**Next:** [7.6 Authentication with NextAuth →](07-06-Authentication-with-NextAuth)
