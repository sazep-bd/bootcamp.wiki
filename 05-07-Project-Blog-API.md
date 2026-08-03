# 5.7 Project: Blog API

## Overview

This is the culmination of Section 5. You'll combine everything — Express, REST design, middleware, Prisma, JWT auth, and Zod validation — into a complete Blog API.

**Endpoints:**
- Auth: Register, Login, Get Current User
- Posts: CRUD with pagination, filtering, and ownership
- Comments: Create, list per post, delete own

---

## Final Project Structure

```
blog-api/
├── prisma/
│   ├── schema.prisma
│   └── seed.js
├── src/
│   ├── index.js
│   ├── app.js
│   ├── lib/
│   │   └── prisma.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   └── comments.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── validate.js
│   │   └── errorHandler.js
│   ├── schemas/
│   │   ├── auth.js
│   │   └── posts.js
│   └── utils/
│       └── errors.js
├── .env
├── .env.example
├── .gitignore
├── package.json
└── package-lock.json
```

---

## Step 1: App Setup

**src/app.js:**

```javascript
import express from "express";
import cors from "cors";
import helmet from "helmet";
import morgan from "morgan";
import authRouter from "./routes/auth.js";
import postsRouter from "./routes/posts.js";
import commentsRouter from "./routes/comments.js";
import { errorHandler } from "./middleware/errorHandler.js";

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(morgan("dev"));
app.use(express.json());

// Routes
app.get("/health", (req, res) => {
    res.json({ status: "ok", timestamp: new Date().toISOString() });
});

app.use("/api/auth", authRouter);
app.use("/api/posts", postsRouter);
app.use("/api/posts", commentsRouter);

// 404 handler
app.use((req, res) => {
    res.status(404).json({
        error: { code: "NOT_FOUND", message: `${req.method} ${req.path} not found` },
    });
});

// Error handler
app.use(errorHandler);

export default app;
```

**src/index.js:**

```javascript
import "dotenv/config";
import app from "./app.js";

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Blog API running at http://localhost:${PORT}`);
});
```

---

## Step 2: Error Handler

**src/middleware/errorHandler.js:**

```javascript
export const errorHandler = (err, req, res, next) => {
    console.error(`[Error] ${err.message}`, err.stack);

    // Prisma known errors
    if (err.code === "P2002") {
        return res.status(409).json({
            error: { code: "CONFLICT", message: "Resource already exists" },
        });
    }

    if (err.code === "P2025") {
        return res.status(404).json({
            error: { code: "NOT_FOUND", message: "Resource not found" },
        });
    }

    const statusCode = err.statusCode || 500;
    res.status(statusCode).json({
        error: {
            code: err.code || "INTERNAL_ERROR",
            message: statusCode === 500 ? "Something went wrong" : err.message,
            ...(process.env.NODE_ENV === "development" && { stack: err.stack }),
        },
    });
};
```

---

## Step 3: Complete Posts Router

**src/routes/posts.js:**

```javascript
import { Router } from "express";
import prisma from "../lib/prisma.js";
import { authenticate } from "../middleware/auth.js";
import { validate } from "../middleware/validate.js";
import { createPostSchema, updatePostSchema, postQuerySchema } from "../schemas/posts.js";

const router = Router();

// LIST POSTS (public)
router.get("/", validate(postQuerySchema, "query"), async (req, res, next) => {
    try {
        const { page, limit, search, published } = req.query;
        const skip = (page - 1) * limit;

        const where = {};
        if (published !== undefined) where.published = published;
        if (search) {
            where.OR = [
                { title: { contains: search, mode: "insensitive" } },
                { content: { contains: search, mode: "insensitive" } },
            ];
        }

        const [posts, total] = await Promise.all([
            prisma.post.findMany({
                where,
                skip,
                take: limit,
                orderBy: { createdAt: "desc" },
                include: {
                    author: { select: { id: true, name: true } },
                    tags: { select: { name: true } },
                    _count: { select: { comments: true } },
                },
            }),
            prisma.post.count({ where }),
        ]);

        res.json({
            data: posts,
            pagination: { page, limit, total, totalPages: Math.ceil(total / limit) },
        });
    } catch (error) {
        next(error);
    }
});

// GET SINGLE POST (public)
router.get("/:id", async (req, res, next) => {
    try {
        const post = await prisma.post.findUnique({
            where: { id: Number(req.params.id) },
            include: {
                author: { select: { id: true, name: true } },
                tags: true,
                comments: {
                    orderBy: { createdAt: "desc" },
                    take: 20,
                },
            },
        });

        if (!post) {
            return res.status(404).json({ error: { code: "NOT_FOUND", message: "Post not found" } });
        }

        res.json({ data: post });
    } catch (error) {
        next(error);
    }
});

// CREATE POST (authenticated)
router.post("/", authenticate, validate(createPostSchema), async (req, res, next) => {
    try {
        const { title, content, published, tags } = req.body;

        const post = await prisma.post.create({
            data: {
                title,
                content,
                published,
                authorId: req.user.id,
                ...(tags && {
                    tags: {
                        connectOrCreate: tags.map(name => ({
                            where: { name },
                            create: { name },
                        })),
                    },
                }),
            },
            include: {
                author: { select: { id: true, name: true } },
                tags: true,
            },
        });

        res.status(201).json({ data: post });
    } catch (error) {
        next(error);
    }
});

// UPDATE POST (owner only)
router.put("/:id", authenticate, validate(updatePostSchema), async (req, res, next) => {
    try {
        const postId = Number(req.params.id);

        // Check ownership
        const existing = await prisma.post.findUnique({ where: { id: postId } });
        if (!existing) {
            return res.status(404).json({ error: { code: "NOT_FOUND", message: "Post not found" } });
        }
        if (existing.authorId !== req.user.id) {
            return res.status(403).json({ error: { code: "FORBIDDEN", message: "Not your post" } });
        }

        const { title, content, published, tags } = req.body;
        const post = await prisma.post.update({
            where: { id: postId },
            data: {
                ...(title && { title }),
                ...(content && { content }),
                ...(published !== undefined && { published }),
                ...(tags && {
                    tags: {
                        set: [], // Remove existing
                        connectOrCreate: tags.map(name => ({
                            where: { name },
                            create: { name },
                        })),
                    },
                }),
            },
            include: { author: { select: { id: true, name: true } }, tags: true },
        });

        res.json({ data: post });
    } catch (error) {
        next(error);
    }
});

// DELETE POST (owner only)
router.delete("/:id", authenticate, async (req, res, next) => {
    try {
        const postId = Number(req.params.id);

        const existing = await prisma.post.findUnique({ where: { id: postId } });
        if (!existing) {
            return res.status(404).json({ error: { code: "NOT_FOUND", message: "Post not found" } });
        }
        if (existing.authorId !== req.user.id) {
            return res.status(403).json({ error: { code: "FORBIDDEN", message: "Not your post" } });
        }

        await prisma.post.delete({ where: { id: postId } });
        res.sendStatus(204);
    } catch (error) {
        next(error);
    }
});

export default router;
```

---

## Step 4: Testing the API

Use Thunder Client or curl:

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@test.com","name":"Alice","password":"password123"}'

# Login (save the token!)
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@test.com","password":"password123"}'

# Create a post (use your token)
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{"title":"My First Post","content":"Hello API!","published":true,"tags":["intro"]}'

# List posts
curl http://localhost:3000/api/posts

# Get single post
curl http://localhost:3000/api/posts/1

# Search posts
curl "http://localhost:3000/api/posts?search=first&published=true"
```

---

## Section 5 Checklist ✅

You've built a production-quality API with:

- [ ] Express.js server with proper structure
- [ ] RESTful endpoint design
- [ ] Middleware pipeline (CORS, helmet, logging, auth, validation)
- [ ] PostgreSQL database with Prisma ORM
- [ ] JWT authentication (register, login, protect routes)
- [ ] Input validation with Zod
- [ ] Consistent error handling
- [ ] Pagination and filtering

---

**Next:** [6.1 React Setup with Vite →](06-01-React-Setup-with-Vite)
