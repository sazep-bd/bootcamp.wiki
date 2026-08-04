# 12.6 Advanced REST API Design

## Beyond Basic CRUD

Section 5 taught you to build REST APIs. This page covers the patterns that separate toy APIs from production-grade ones — API documentation, versioning, rate limiting, pagination strategies, filtering, and error standards.

> **Video:** [REST API Design Best Practices](https://www.youtube.com/watch?v=1Wl-rtew1_E) — Caleb Curry

> **Video:** [API Design Principles Every Developer Should Know](https://www.youtube.com/watch?v=_gQaygjm_hg) — IBM Technology

---

## API Documentation with OpenAPI (Swagger)

**OpenAPI** (formerly Swagger) is the industry standard for API documentation. It produces interactive docs where developers can try endpoints directly in the browser.

> **Video:** [OpenAPI / Swagger Explained](https://www.youtube.com/watch?v=YmVPl0QIRE8) — IBM Technology

> **Video:** [Document Your API with Swagger](https://www.youtube.com/watch?v=S8kmHtQeflo) — Traversy Media

### Setup with swagger-jsdoc + swagger-ui-express

```bash
npm install swagger-jsdoc swagger-ui-express
```

**src/docs/swagger.js:**

```javascript
import swaggerJsdoc from "swagger-jsdoc";
import swaggerUi from "swagger-ui-express";

const options = {
  definition: {
    openapi: "3.0.0",
    info: {
      title: "Blog API",
      version: "1.0.0",
      description: "A RESTful API for a blog application",
      contact: { name: "Your Name", email: "you@example.com" },
    },
    servers: [
      { url: "http://localhost:3000", description: "Development" },
      { url: "https://api.myapp.com", description: "Production" },
    ],
    components: {
      securitySchemes: {
        bearerAuth: {
          type: "http",
          scheme: "bearer",
          bearerFormat: "JWT",
        },
      },
    },
  },
  apis: ["./src/routes/*.js"], // Files with JSDoc annotations
};

const spec = swaggerJsdoc(options);

export function setupSwagger(app) {
  app.use("/api/docs", swaggerUi.serve, swaggerUi.setup(spec));
  app.get("/api/docs.json", (req, res) => res.json(spec));
}
```

**src/app.js:**

```javascript
import { setupSwagger } from "./docs/swagger.js";

// After routes are defined
setupSwagger(app);
// Docs available at: http://localhost:3000/api/docs
```

### Annotating Routes with JSDoc

```javascript
/**
 * @openapi
 * /api/posts:
 *   get:
 *     summary: List all posts
 *     tags: [Posts]
 *     parameters:
 *       - in: query
 *         name: page
 *         schema:
 *           type: integer
 *           default: 1
 *         description: Page number
 *       - in: query
 *         name: limit
 *         schema:
 *           type: integer
 *           default: 10
 *         description: Items per page
 *       - in: query
 *         name: search
 *         schema:
 *           type: string
 *         description: Search in title and content
 *     responses:
 *       200:
 *         description: List of posts
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 data:
 *                   type: array
 *                   items:
 *                     $ref: '#/components/schemas/Post'
 *                 pagination:
 *                   $ref: '#/components/schemas/Pagination'
 */
router.get("/", async (req, res, next) => {
  // ...
});

/**
 * @openapi
 * /api/posts:
 *   post:
 *     summary: Create a new post
 *     tags: [Posts]
 *     security:
 *       - bearerAuth: []
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             $ref: '#/components/schemas/CreatePostInput'
 *     responses:
 *       201:
 *         description: Post created
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 data:
 *                   $ref: '#/components/schemas/Post'
 *       400:
 *         description: Validation error
 *       401:
 *         description: Unauthorized
 */
router.post("/", authenticate, validate(createPostSchema), async (req, res, next) => {
  // ...
});
```

### Schema Definitions

```javascript
/**
 * @openapi
 * components:
 *   schemas:
 *     Post:
 *       type: object
 *       properties:
 *         id:
 *           type: integer
 *         title:
 *           type: string
 *         content:
 *           type: string
 *         published:
 *           type: boolean
 *         author:
 *           $ref: '#/components/schemas/Author'
 *         createdAt:
 *           type: string
 *           format: date-time
 *
 *     CreatePostInput:
 *       type: object
 *       required: [title, content]
 *       properties:
 *         title:
 *           type: string
 *           minLength: 1
 *           maxLength: 200
 *         content:
 *           type: string
 *           minLength: 1
 *         published:
 *           type: boolean
 *           default: false
 *         tags:
 *           type: array
 *           items:
 *             type: string
 *
 *     Pagination:
 *       type: object
 *       properties:
 *         page:
 *           type: integer
 *         limit:
 *           type: integer
 *         total:
 *           type: integer
 *         totalPages:
 *           type: integer
 *
 *     Author:
 *       type: object
 *       properties:
 *         id:
 *           type: integer
 *         name:
 *           type: string
 *
 *     Error:
 *       type: object
 *       properties:
 *         error:
 *           type: object
 *           properties:
 *             code:
 *               type: string
 *             message:
 *               type: string
 */
```

Visit `http://localhost:3000/api/docs` — you get interactive documentation where anyone can try your API.

---

## Alternative: OpenAPI Spec First (Design-First)

Instead of generating docs from code, write the spec first then generate code:

**openapi.yaml:**

```yaml
openapi: 3.0.0
info:
  title: Blog API
  version: 1.0.0
paths:
  /api/posts:
    get:
      summary: List posts
      parameters:
        - name: page
          in: query
          schema:
            type: integer
      responses:
        "200":
          description: Success
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/Post"
```

**Benefits of spec-first:**
- Frontend and backend can develop in parallel
- Generate client SDKs automatically
- API contract is version-controlled
- Tools: Stoplight Studio, Swagger Editor (free)

---

## Advanced Pagination

### Cursor-Based (scalable — used by Slack, Stripe, GitHub)

```javascript
// Instead of page numbers, use a cursor (last item's ID)
// GET /api/posts?cursor=abc123&limit=20

router.get("/", async (req, res) => {
  const { cursor, limit = 20 } = req.query;

  const posts = await prisma.post.findMany({
    take: Number(limit) + 1, // Fetch one extra to check if there's more
    ...(cursor && {
      skip: 1,
      cursor: { id: cursor },
    }),
    orderBy: { createdAt: "desc" },
  });

  const hasMore = posts.length > limit;
  const data = hasMore ? posts.slice(0, -1) : posts;
  const nextCursor = hasMore ? data[data.length - 1].id : null;

  res.json({
    data,
    pagination: {
      hasMore,
      nextCursor,
    },
  });
});
```

**Why cursor > offset?**
- Offset pagination breaks when items are added/deleted between pages
- Cursor is consistent — always picks up where you left off
- Much faster on large datasets (no `OFFSET 10000`)

---

## Advanced Filtering

```javascript
// GET /api/posts?filter[published]=true&filter[author]=5&sort=-createdAt&fields=id,title

router.get("/", async (req, res) => {
  const { filter = {}, sort = "-createdAt", fields } = req.query;

  // Build where clause from filters
  const where = {};
  if (filter.published !== undefined) where.published = filter.published === "true";
  if (filter.author) where.authorId = Number(filter.author);
  if (filter.tag) where.tags = { some: { name: filter.tag } };

  // Parse sort (- prefix = descending)
  const orderBy = sort.startsWith("-")
    ? { [sort.slice(1)]: "desc" }
    : { [sort]: "asc" };

  // Parse field selection
  const select = fields
    ? Object.fromEntries(fields.split(",").map(f => [f.trim(), true]))
    : undefined;

  const posts = await prisma.post.findMany({ where, orderBy, select });
  res.json({ data: posts });
});
```

---

## API Versioning Strategies

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| URL path | `/api/v1/posts` | Clear, easy to route | URL changes |
| Header | `Accept: application/vnd.api.v2+json` | Clean URLs | Hard to test in browser |
| Query param | `/api/posts?version=2` | Easy to add | Ugly |

**Recommendation:** URL path versioning (`/api/v1/`) — it's the most common and simplest to implement:

```javascript
import v1Routes from "./routes/v1/index.js";
import v2Routes from "./routes/v2/index.js";

app.use("/api/v1", v1Routes);
app.use("/api/v2", v2Routes);
```

---

## Standardized Error Format (RFC 7807)

```javascript
// Problem Details for HTTP APIs (RFC 7807)
function createError(status, type, title, detail, extras = {}) {
  return {
    status,
    type: `https://api.myapp.com/errors/${type}`,
    title,
    detail,
    ...extras,
  };
}

// Usage
res.status(404).json(createError(
  404,
  "not-found",
  "Resource Not Found",
  "Post with ID 42 does not exist",
  { instance: "/api/posts/42" }
));

res.status(422).json(createError(
  422,
  "validation-error",
  "Validation Failed",
  "One or more fields are invalid",
  {
    errors: [
      { field: "title", message: "Required", pointer: "/body/title" },
      { field: "email", message: "Invalid format", pointer: "/body/email" },
    ],
  }
));
```

---

## HATEOAS (Hypermedia Links)

Include links to related resources in responses:

```json
{
  "data": {
    "id": 1,
    "title": "My Post",
    "author": { "id": 5, "name": "Alice" },
    "_links": {
      "self": { "href": "/api/posts/1" },
      "author": { "href": "/api/users/5" },
      "comments": { "href": "/api/posts/1/comments" },
      "update": { "href": "/api/posts/1", "method": "PUT" },
      "delete": { "href": "/api/posts/1", "method": "DELETE" }
    }
  }
}
```

Clients discover available actions from the response — no hardcoded URLs.

---

## Rate Limiting (Advanced)

```javascript
import rateLimit from "express-rate-limit";

// Different limits for different endpoints
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
});

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // Only 5 login attempts per 15 min
  message: { error: { code: "RATE_LIMITED", message: "Too many attempts, try later" } },
});

app.use("/api/", generalLimiter);
app.use("/api/auth/login", authLimiter);
```

Response headers tell clients their limits:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1704067200
```

---

## ETag and Caching

```javascript
import etag from "etag";

router.get("/api/posts/:id", async (req, res) => {
  const post = await prisma.post.findUnique({ where: { id: Number(req.params.id) } });
  const tag = etag(JSON.stringify(post));

  // If client has the same version, return 304 (not modified)
  if (req.headers["if-none-match"] === tag) {
    return res.sendStatus(304);
  }

  res.set("ETag", tag);
  res.set("Cache-Control", "private, max-age=60"); // Cache for 60s
  res.json({ data: post });
});
```

---

## Summary

- **OpenAPI/Swagger** — interactive API documentation (industry requirement)
- **Cursor pagination** — scalable, consistent (replaces offset for large datasets)
- **Advanced filtering** — query params for filter, sort, field selection
- **URL versioning** — `/api/v1/` is the most common strategy
- **RFC 7807** — standardized error format with type, title, detail
- **HATEOAS** — include links to related resources and actions
- **Rate limiting** — per-endpoint with headers showing remaining quota
- **ETag caching** — reduce bandwidth with 304 Not Modified

---

**Next:** [14.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
