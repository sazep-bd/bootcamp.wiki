# 13.7 Headless CMS and GraphQL

## What is a Headless CMS?

A **Headless CMS** is a content management system that provides content via an API — no frontend attached. You build your own frontend (Next.js) and pull content from the CMS.

```
Traditional CMS (WordPress):
  CMS → Generates HTML pages → Browser

Headless CMS:
  CMS (content only) → API (REST or GraphQL) → Your Next.js app → Browser
```

**Why headless?**
- Use any frontend framework (Next.js, React, mobile apps)
- Better performance (static generation, CDN)
- Content editors use a friendly dashboard
- Developers have full control over the frontend
- Same content powers website + mobile app + marketing emails

> **Video:** [Headless CMS Explained in 100 Seconds](https://www.youtube.com/watch?v=-Uor3I0n_vQ) — Fireship

> **Video:** [What is a Headless CMS?](https://www.youtube.com/watch?v=UE3MkMfzJXo) — Sanity.io

---

## Popular Headless CMS Options

| CMS | Type | Free Tier | API | Best For |
|-----|------|-----------|-----|----------|
| **Contentful** | Cloud (SaaS) | 5 users, 25K records | REST + GraphQL | Enterprise, large teams |
| **Sanity** | Cloud + Open Source | Generous free tier | GROQ + GraphQL | Flexibility, real-time |
| **Strapi** | Self-hosted (open source) | Unlimited (you host it) | REST + GraphQL | Full control, free |
| **Hygraph** (GraphCMS) | Cloud | 2 users, 1K records | GraphQL-native | GraphQL-first projects |
| **Payload CMS** | Self-hosted (open source) | Unlimited | REST + GraphQL | TypeScript-native, Next.js |

For this guide, we'll use **Hygraph** (free, GraphQL-native, no hosting needed) and show the pattern with **Strapi** for self-hosted.

---

## What is GraphQL?

**GraphQL** is a query language for APIs — an alternative to REST. Instead of the server deciding what data to return, the **client specifies exactly what it needs**.

> **Video:** [GraphQL Explained in 100 Seconds](https://www.youtube.com/watch?v=eIQh02xuVw4) — Fireship

> **Video:** [GraphQL Full Course for Beginners](https://www.youtube.com/watch?v=5199E50O7SI) — freeCodeCamp

### REST vs GraphQL

```
REST: Multiple endpoints, server decides shape
  GET /api/posts         → all fields for all posts
  GET /api/posts/1       → all fields for post 1
  GET /api/posts/1/author → separate request for author

GraphQL: One endpoint, client decides shape
  POST /graphql
  query {
    post(id: 1) {
      title
      content
      author { name avatar }
    }
  }
```

| | REST | GraphQL |
|---|---|---|
| Endpoints | Multiple (`/posts`, `/users`, `/comments`) | Single (`/graphql`) |
| Data fetching | Server decides what to return | Client specifies exactly what it needs |
| Over-fetching | Common (get 20 fields, need 3) | Eliminated |
| Under-fetching | Common (need related data = multiple requests) | Eliminated (get nested data in one query) |
| Learning curve | Lower | Higher |
| Best for | Simple CRUD, public APIs | Complex data, nested relationships, CMS |

> **Note:** GraphQL doesn't replace REST — it's a different tool for different situations. CMS content (deeply nested, varied shapes) is where GraphQL shines. Simple CRUD APIs are often simpler with REST.

---

## Setup: Hygraph (Free Cloud GraphQL CMS)

### Step 1: Create Account

1. Go to https://hygraph.com → Sign up free
2. Create a new project → "Blog" template (or blank)
3. You get a GraphQL API endpoint immediately

### Step 2: Define Your Content Model

In the Hygraph dashboard:

1. **Schema** → Add Model: "Post"
   - `title` (Single line text, required)
   - `slug` (Slug, auto-generated from title)
   - `content` (Rich text)
   - `excerpt` (Multi-line text)
   - `coverImage` (Asset)
   - `author` (Reference → Author model)
   - `publishedAt` (Date and time)

2. **Schema** → Add Model: "Author"
   - `name` (Single line text)
   - `bio` (Multi-line text)
   - `avatar` (Asset)

3. **Content** → Add a few posts with the content editor

### Step 3: Get Your API Endpoint

Settings → API Access → Content API endpoint:
```
https://api-us-east-1.hygraph.com/v2/YOUR_PROJECT_ID/master
```

Set permissions: Settings → API Access → Public Content API → enable "Read"

---

## Querying GraphQL from Next.js

### Install GraphQL Client

```bash
npm install graphql-request graphql
```

### Create the Client

**src/lib/hygraph.js:**

```javascript
import { GraphQLClient } from "graphql-request";

const endpoint = process.env.HYGRAPH_ENDPOINT;

export const hygraph = new GraphQLClient(endpoint, {
  headers: {
    Authorization: `Bearer ${process.env.HYGRAPH_TOKEN}`, // Optional for public content
  },
});
```

**.env.local:**

```env
HYGRAPH_ENDPOINT=https://api-us-east-1.hygraph.com/v2/YOUR_PROJECT_ID/master
```

---

## Fetching Content in Next.js Server Components

**src/app/blog/page.js:**

```jsx
import { hygraph } from "@/lib/hygraph";
import { gql } from "graphql-request";
import Link from "next/link";

const GET_POSTS = gql`
  query GetPosts {
    posts(orderBy: publishedAt_DESC, first: 10) {
      id
      title
      slug
      excerpt
      publishedAt
      coverImage {
        url
      }
      author {
        name
        avatar {
          url
        }
      }
    }
  }
`;

export default async function BlogPage() {
  const { posts } = await hygraph.request(GET_POSTS);

  return (
    <div className="max-w-4xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">Blog</h1>
      <div className="space-y-8">
        {posts.map((post) => (
          <article key={post.id} className="border-b pb-8">
            {post.coverImage && (
              <img src={post.coverImage.url} alt={post.title}
                className="w-full h-48 object-cover rounded-lg mb-4" />
            )}
            <Link href={`/blog/${post.slug}`}>
              <h2 className="text-2xl font-semibold hover:text-blue-600">{post.title}</h2>
            </Link>
            <p className="text-gray-600 mt-2">{post.excerpt}</p>
            <div className="flex items-center gap-3 mt-4">
              {post.author.avatar && (
                <img src={post.author.avatar.url} alt={post.author.name}
                  className="w-8 h-8 rounded-full" />
              )}
              <span className="text-sm text-gray-500">{post.author.name}</span>
              <span className="text-sm text-gray-400">
                {new Date(post.publishedAt).toLocaleDateString()}
              </span>
            </div>
          </article>
        ))}
      </div>
    </div>
  );
}
```

### Single Post Page

**src/app/blog/[slug]/page.js:**

```jsx
import { hygraph } from "@/lib/hygraph";
import { gql } from "graphql-request";
import { notFound } from "next/navigation";

const GET_POST = gql`
  query GetPost($slug: String!) {
    post(where: { slug: $slug }) {
      title
      content {
        html
      }
      publishedAt
      author {
        name
        bio
        avatar { url }
      }
    }
  }
`;

export default async function PostPage({ params }) {
  const { slug } = await params;
  const { post } = await hygraph.request(GET_POST, { slug });

  if (!post) notFound();

  return (
    <article className="max-w-3xl mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold mb-4">{post.title}</h1>
      <div className="flex items-center gap-3 mb-8 text-gray-600">
        <img src={post.author.avatar?.url} className="w-10 h-10 rounded-full" />
        <span>{post.author.name}</span>
        <span>•</span>
        <time>{new Date(post.publishedAt).toLocaleDateString()}</time>
      </div>
      <div className="prose prose-lg max-w-none"
        dangerouslySetInnerHTML={{ __html: post.content.html }}
      />
    </article>
  );
}

// Generate static pages at build time
export async function generateStaticParams() {
  const { posts } = await hygraph.request(gql`
    query { posts { slug } }
  `);
  return posts.map((post) => ({ slug: post.slug }));
}
```

---

## Static Generation + Incremental Revalidation

```jsx
// In Next.js, Server Components fetch data at BUILD time by default.
// To revalidate periodically:

export const revalidate = 3600; // Revalidate every hour

// Or on-demand when content changes (webhook):
// src/app/api/revalidate/route.js
import { revalidatePath } from "next/cache";

export async function POST(request) {
  const secret = request.headers.get("x-webhook-secret");
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: "Invalid secret" }, { status: 401 });
  }

  revalidatePath("/blog");
  return Response.json({ revalidated: true });
}
```

Set up a webhook in Hygraph: Settings → Webhooks → point to `/api/revalidate`.

---

## Self-Hosted Alternative: Strapi

For full control (free, open source):

```bash
npx create-strapi@latest my-cms
cd my-cms
npm run develop
```

Dashboard at http://localhost:1337/admin. Strapi provides both REST and GraphQL:

```bash
# Enable GraphQL plugin
npm install @strapi/plugin-graphql
```

GraphQL playground at: `http://localhost:1337/graphql`

---

## GraphQL Mutations (Writing Data)

If your CMS supports it (or you build your own GraphQL API):

```graphql
mutation CreateComment($postId: ID!, $content: String!, $author: String!) {
  createComment(data: {
    post: { connect: { id: $postId } }
    content: $content
    authorName: $author
  }) {
    id
    content
    createdAt
  }
}
```

```javascript
await hygraph.request(CREATE_COMMENT, {
  postId: "abc123",
  content: "Great article!",
  author: "Alice",
});
```

---

## When to Use What

| Scenario | Recommendation |
|----------|---------------|
| Blog/marketing site | Headless CMS + Next.js (static) |
| E-commerce product pages | Headless CMS for content, custom API for cart/orders |
| Internal app/dashboard | REST or GraphQL API (no CMS needed) |
| Mobile + Web sharing content | Headless CMS (one API, multiple frontends) |
| Simple CRUD app | REST API (Section 5 approach) |
| Complex nested data | GraphQL |

---

## Summary

- **Headless CMS** separates content management from frontend — content editors use a dashboard, developers build the UI
- **GraphQL** lets clients request exactly the data they need (no over/under-fetching)
- **Hygraph** is free and GraphQL-native — great for learning
- **Strapi** is self-hosted and open source — full control
- Next.js Server Components + GraphQL = content fetched at build time, fast static pages
- Use webhooks for on-demand revalidation when content changes
- `generateStaticParams` pre-builds all pages for performance

---

**Next:** [14.1 TypeScript Project Setup →](14-01-TypeScript-Project-Setup)
