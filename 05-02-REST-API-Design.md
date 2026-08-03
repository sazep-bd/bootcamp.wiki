# 5.2 REST API Design

## What is a REST API?

**REST** (Representational State Transfer) is a set of conventions for building web APIs. It uses HTTP methods and URLs to perform operations on resources.

A **resource** is any data your API manages — users, posts, comments, products, etc.

> **Video:** [REST API Explained in 5 Minutes](https://www.youtube.com/watch?v=-MTSQjw5DrM) — IBM Technology

> **Video:** [RESTful APIs in 100 Seconds](https://www.youtube.com/watch?v=-mN3VyJuCjM) — Fireship

---

## REST Principles

1. **Resources are nouns** — URLs represent things, not actions
2. **HTTP methods are verbs** — They define what to do
3. **Stateless** — Each request contains all the info needed
4. **Consistent** — Same patterns for all resources

---

## HTTP Methods & CRUD

| Method | CRUD Operation | URL Example | Description |
|--------|---------------|-------------|-------------|
| GET | Read | `/api/posts` | List all posts |
| GET | Read | `/api/posts/5` | Get post #5 |
| POST | Create | `/api/posts` | Create a new post |
| PUT | Update (full) | `/api/posts/5` | Replace post #5 |
| PATCH | Update (partial) | `/api/posts/5` | Update parts of post #5 |
| DELETE | Delete | `/api/posts/5` | Delete post #5 |

---

## URL Design

### Good URLs (nouns, plural)

```
GET    /api/users              List users
GET    /api/users/42           Get user 42
POST   /api/users              Create user
PUT    /api/users/42           Update user 42
DELETE /api/users/42           Delete user 42

GET    /api/posts/5/comments   Comments for post 5
POST   /api/posts/5/comments   Add comment to post 5
```

### Bad URLs (avoid)

```
GET /api/getUsers          ← Verb in URL
GET /api/user/list         ← Use plural
POST /api/createUser       ← Verb in URL
GET /api/posts/delete/5    ← Use DELETE method
```

---

## HTTP Status Codes

### Success (2xx)

| Code | Name | When to use |
|------|------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE (nothing to return) |

### Client Error (4xx)

| Code | Name | When to use |
|------|------|-------------|
| 400 | Bad Request | Invalid input/validation failed |
| 401 | Unauthorized | Not authenticated (no token) |
| 403 | Forbidden | Authenticated but no permission |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate (e.g., email already exists) |
| 422 | Unprocessable Entity | Valid format but semantically wrong |

### Server Error (5xx)

| Code | Name | When to use |
|------|------|-------------|
| 500 | Internal Server Error | Something broke on the server |
| 503 | Service Unavailable | Server overloaded or down |

---

## Request & Response Formats

### Request Body (POST/PUT)

```json
{
  "title": "My Blog Post",
  "content": "This is the content...",
  "published": true,
  "tags": ["javascript", "nodejs"]
}
```

### Success Response

```json
{
  "data": {
    "id": 1,
    "title": "My Blog Post",
    "content": "This is the content...",
    "published": true,
    "tags": ["javascript", "nodejs"],
    "createdAt": "2025-01-15T10:30:00Z",
    "updatedAt": "2025-01-15T10:30:00Z"
  }
}
```

### List Response (with pagination)

```json
{
  "data": [
    { "id": 1, "title": "Post 1" },
    { "id": 2, "title": "Post 2" }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 42,
    "totalPages": 5
  }
}
```

### Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "title", "message": "Title is required" },
      { "field": "email", "message": "Must be a valid email" }
    ]
  }
}
```

---

## Implementing in Express

```javascript
import { Router } from "express";

const router = Router();

// In-memory data (we'll replace with a database later)
let posts = [
    { id: 1, title: "First Post", content: "Hello!", published: true, createdAt: new Date().toISOString() },
];
let nextId = 2;

// LIST — GET /api/posts
router.get("/", (req, res) => {
    const { published, page = 1, limit = 10 } = req.query;

    let filtered = posts;
    if (published !== undefined) {
        filtered = posts.filter(p => p.published === (published === "true"));
    }

    const start = (page - 1) * limit;
    const paginated = filtered.slice(start, start + Number(limit));

    res.json({
        data: paginated,
        pagination: {
            page: Number(page),
            limit: Number(limit),
            total: filtered.length,
            totalPages: Math.ceil(filtered.length / limit),
        },
    });
});

// GET ONE — GET /api/posts/:id
router.get("/:id", (req, res) => {
    const post = posts.find(p => p.id === Number(req.params.id));

    if (!post) {
        return res.status(404).json({
            error: { code: "NOT_FOUND", message: "Post not found" },
        });
    }

    res.json({ data: post });
});

// CREATE — POST /api/posts
router.post("/", (req, res) => {
    const { title, content, published = false } = req.body;

    if (!title || !content) {
        return res.status(400).json({
            error: {
                code: "VALIDATION_ERROR",
                message: "Title and content are required",
            },
        });
    }

    const newPost = {
        id: nextId++,
        title,
        content,
        published,
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
    };

    posts.push(newPost);
    res.status(201).json({ data: newPost });
});

// UPDATE — PUT /api/posts/:id
router.put("/:id", (req, res) => {
    const index = posts.findIndex(p => p.id === Number(req.params.id));

    if (index === -1) {
        return res.status(404).json({
            error: { code: "NOT_FOUND", message: "Post not found" },
        });
    }

    const { title, content, published } = req.body;
    posts[index] = {
        ...posts[index],
        title: title ?? posts[index].title,
        content: content ?? posts[index].content,
        published: published ?? posts[index].published,
        updatedAt: new Date().toISOString(),
    };

    res.json({ data: posts[index] });
});

// DELETE — DELETE /api/posts/:id
router.delete("/:id", (req, res) => {
    const index = posts.findIndex(p => p.id === Number(req.params.id));

    if (index === -1) {
        return res.status(404).json({
            error: { code: "NOT_FOUND", message: "Post not found" },
        });
    }

    posts.splice(index, 1);
    res.sendStatus(204);
});

export default router;
```

---

## API Versioning

Prefix your URLs with a version:

```
/api/v1/posts
/api/v2/posts
```

This lets you make breaking changes without disrupting existing clients.

---

## Summary

- REST uses HTTP methods + URLs to perform CRUD operations
- URLs are nouns (plural), methods are verbs
- Use appropriate status codes (201 for created, 404 for not found, etc.)
- Consistent response format: `{ data }` for success, `{ error }` for failures
- Include pagination for list endpoints
- Version your API (`/api/v1/`)

---

**Next:** [5.3 Middleware →](05-03-Middleware)
