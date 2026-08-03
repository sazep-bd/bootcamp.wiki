# 5.4 Database with Prisma

## Why a Database?

So far we've stored data in memory (lost on restart) or JSON files (limited). A real database gives you:
- Persistent data
- Fast queries on millions of records
- Relationships between data
- Concurrent access from multiple users
- Data integrity (constraints, transactions)

---

## PostgreSQL

We'll use **PostgreSQL** — the most popular open-source relational database. It's used by Instagram, Spotify, and Netflix.

### Install PostgreSQL

**macOS (Homebrew):**
```bash
brew install postgresql@16
brew services start postgresql@16
```

**Windows:** Download from https://www.postgresql.org/download/windows/

**Or use Docker (recommended):**
```bash
docker run --name postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16
```

### Create a Database

```bash
createdb blog_api
# Or if using Docker:
docker exec -it postgres psql -U postgres -c "CREATE DATABASE blog_api;"
```

---

## What is Prisma?

**Prisma** is a modern ORM (Object-Relational Mapping) for Node.js. It lets you interact with your database using JavaScript instead of raw SQL.

**Why Prisma over raw SQL:**
- Type-safe queries (catches errors before runtime)
- Auto-generated client with IntelliSense
- Easy migrations (schema changes)
- Works with PostgreSQL, MySQL, SQLite, MongoDB

> **Video:** [Prisma ORM Tutorial for Beginners](https://www.youtube.com/watch?v=RebA5J-rlwg) — Web Dev Simplified

> **Video:** [Prisma in 100 Seconds](https://www.youtube.com/watch?v=rLRIB6AF2Dg) — Fireship

> **Note:** An ORM (Object-Relational Mapping) translates between your code's objects and the database's tables. Instead of writing `SELECT * FROM users WHERE id = 5`, you write `prisma.user.findUnique({ where: { id: 5 } })`. The ORM generates the SQL for you. Alternatives include Drizzle ORM (lighter, more SQL-like) and Knex.js (query builder).

---

## Setup Prisma

```bash
npm install prisma --save-dev
npm install @prisma/client
npx prisma init
```

This creates:
- `prisma/schema.prisma` — your database schema
- `.env` — with DATABASE_URL

### Configure the Database URL

Edit `.env`:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/blog_api"
```

---

## Define Your Schema

Edit `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  password  String
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        Int       @id @default(autoincrement())
  title     String
  content   String
  published Boolean   @default(false)
  author    User      @relation(fields: [authorId], references: [id])
  authorId  Int
  tags      Tag[]
  comments  Comment[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Comment {
  id        Int      @id @default(autoincrement())
  content   String
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  postId    Int
  authorName String
  createdAt DateTime @default(now())
}

model Tag {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]
}
```

### Schema Explanation

| Syntax | Meaning |
|--------|---------|
| `@id` | Primary key |
| `@default(autoincrement())` | Auto-increment number |
| `@unique` | No duplicates allowed |
| `@default(now())` | Set to current timestamp |
| `@updatedAt` | Auto-update on change |
| `@relation` | Foreign key relationship |
| `Post[]` | One-to-many (user has many posts) |

---

## Run Migrations

Create the database tables:

```bash
npx prisma migrate dev --name init
```

This:
1. Creates SQL from your schema
2. Runs it against your database
3. Generates the Prisma Client

### View your database

```bash
npx prisma studio
```

Opens a browser UI at http://localhost:5555 where you can view/edit data.

---

## Using Prisma Client

Create a shared client instance:

**src/lib/prisma.js:**

```javascript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export default prisma;
```

### CRUD Operations

```javascript
import prisma from "../lib/prisma.js";

// CREATE
const user = await prisma.user.create({
    data: {
        email: "alice@example.com",
        name: "Alice",
        password: "hashed_password_here",
    },
});

// READ (many)
const users = await prisma.user.findMany({
    select: { id: true, name: true, email: true }, // Only these fields
});

// READ (one)
const user = await prisma.user.findUnique({
    where: { id: 1 },
    include: { posts: true }, // Include related posts
});

// UPDATE
const updated = await prisma.user.update({
    where: { id: 1 },
    data: { name: "Alice Smith" },
});

// DELETE
await prisma.user.delete({
    where: { id: 1 },
});
```

### Query Filters

```javascript
// Complex queries
const posts = await prisma.post.findMany({
    where: {
        published: true,
        author: { name: { contains: "Alice" } },
        title: { contains: "JavaScript", mode: "insensitive" },
    },
    orderBy: { createdAt: "desc" },
    skip: 0,   // Offset (for pagination)
    take: 10,  // Limit
    include: {
        author: { select: { name: true, email: true } },
        tags: true,
        _count: { select: { comments: true } },
    },
});
```

### Create with Relations

```javascript
// Create a post with tags
const post = await prisma.post.create({
    data: {
        title: "Learning Prisma",
        content: "Prisma is great!",
        authorId: 1,
        tags: {
            connectOrCreate: [
                { where: { name: "prisma" }, create: { name: "prisma" } },
                { where: { name: "nodejs" }, create: { name: "nodejs" } },
            ],
        },
    },
    include: { tags: true, author: true },
});
```

---

## Express + Prisma Integration

**src/routes/posts.js:**

```javascript
import { Router } from "express";
import prisma from "../lib/prisma.js";

const router = Router();

router.get("/", async (req, res, next) => {
    try {
        const { page = 1, limit = 10, published } = req.query;
        const skip = (Number(page) - 1) * Number(limit);

        const where = published !== undefined
            ? { published: published === "true" }
            : {};

        const [posts, total] = await Promise.all([
            prisma.post.findMany({
                where,
                skip,
                take: Number(limit),
                orderBy: { createdAt: "desc" },
                include: {
                    author: { select: { id: true, name: true } },
                    _count: { select: { comments: true } },
                },
            }),
            prisma.post.count({ where }),
        ]);

        res.json({
            data: posts,
            pagination: {
                page: Number(page),
                limit: Number(limit),
                total,
                totalPages: Math.ceil(total / Number(limit)),
            },
        });
    } catch (error) {
        next(error);
    }
});

router.post("/", async (req, res, next) => {
    try {
        const { title, content, published, authorId } = req.body;

        const post = await prisma.post.create({
            data: { title, content, published, authorId },
            include: { author: { select: { id: true, name: true } } },
        });

        res.status(201).json({ data: post });
    } catch (error) {
        next(error);
    }
});

export default router;
```

---

## Seeding

Populate your database with test data:

**prisma/seed.js:**

```javascript
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();

const seed = async () => {
    await prisma.user.create({
        data: {
            email: "alice@example.com",
            name: "Alice",
            password: "hashed_password",
            posts: {
                create: [
                    { title: "First Post", content: "Hello world!", published: true },
                    { title: "Draft Post", content: "Work in progress" },
                ],
            },
        },
    });

    console.log("Database seeded!");
};

seed()
    .catch(console.error)
    .finally(() => prisma.$disconnect());
```

Add to `package.json`:
```json
"prisma": {
  "seed": "node prisma/seed.js"
}
```

Run: `npx prisma db seed`

---

## Summary

- PostgreSQL is a robust relational database
- Prisma provides type-safe database access
- Define schemas in `schema.prisma`
- `npx prisma migrate dev` creates/updates tables
- Use `findMany`, `findUnique`, `create`, `update`, `delete`
- `include` and `select` control what data is returned
- Always use try/catch and pass errors to `next()`

---

**Next:** [5.5 Authentication with JWT →](05-05-Authentication-with-JWT)
