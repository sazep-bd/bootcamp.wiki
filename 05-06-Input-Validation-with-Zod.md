# 5.6 Input Validation with Zod

## Why Validate Input?

Never trust data from clients. Users might:
- Send empty or missing fields
- Send wrong types (string instead of number)
- Send malicious data (SQL injection, XSS)
- Exceed length limits

Validation catches bad data at the gate before it causes problems.

---

## What is Zod?

**Zod** is a TypeScript-first schema validation library. It lets you define schemas (shapes of data) and validate incoming data against them.

```bash
npm install zod
```

---

## Basic Schemas

```javascript
import { z } from "zod";

// String
const nameSchema = z.string().min(2).max(50);

// Number
const ageSchema = z.number().int().min(0).max(150);

// Email
const emailSchema = z.string().email();

// Boolean
const publishedSchema = z.boolean();

// Validate
nameSchema.parse("Alice");      // ✓ Returns "Alice"
nameSchema.parse("");            // ✗ Throws ZodError
nameSchema.safeParse("");        // { success: false, error: ZodError }
```

---

## Object Schemas

Define the shape of request bodies:

```javascript
import { z } from "zod";

// Registration schema
const registerSchema = z.object({
    email: z.string().email("Invalid email format"),
    name: z.string().min(2, "Name must be at least 2 characters").max(50),
    password: z.string().min(8, "Password must be at least 8 characters"),
});

// Post creation schema
const createPostSchema = z.object({
    title: z.string().min(1, "Title is required").max(200),
    content: z.string().min(1, "Content is required"),
    published: z.boolean().default(false),
    tags: z.array(z.string()).max(10).optional(),
});

// Post update schema (all fields optional)
const updatePostSchema = z.object({
    title: z.string().min(1).max(200).optional(),
    content: z.string().min(1).optional(),
    published: z.boolean().optional(),
    tags: z.array(z.string()).max(10).optional(),
});

// Query params schema
const paginationSchema = z.object({
    page: z.coerce.number().int().min(1).default(1),
    limit: z.coerce.number().int().min(1).max(100).default(10),
    published: z.enum(["true", "false"]).optional(),
});
```

---

## Validation Middleware

Create a reusable middleware that validates request data:

**src/middleware/validate.js:**

```javascript
import { z } from "zod";

export const validate = (schema, source = "body") => {
    return (req, res, next) => {
        const result = schema.safeParse(req[source]);

        if (!result.success) {
            const errors = result.error.errors.map(err => ({
                field: err.path.join("."),
                message: err.message,
            }));

            return res.status(400).json({
                error: {
                    code: "VALIDATION_ERROR",
                    message: "Invalid input",
                    details: errors,
                },
            });
        }

        // Replace with parsed (and coerced/defaulted) data
        req[source] = result.data;
        next();
    };
};
```

### Using the Middleware

```javascript
import { Router } from "express";
import { validate } from "../middleware/validate.js";
import { createPostSchema, updatePostSchema, paginationSchema } from "../schemas/posts.js";
import { authenticate } from "../middleware/auth.js";

const router = Router();

// Validate query params
router.get("/", validate(paginationSchema, "query"), async (req, res, next) => {
    // req.query is now validated and typed
    const { page, limit, published } = req.query;
    // ...
});

// Validate body
router.post("/", authenticate, validate(createPostSchema), async (req, res, next) => {
    // req.body is guaranteed to have title, content, published
    const { title, content, published, tags } = req.body;
    // ...
});

// Validate update
router.put("/:id", authenticate, validate(updatePostSchema), async (req, res, next) => {
    // req.body has only the provided optional fields
    // ...
});
```

---

## Common Zod Patterns

```javascript
import { z } from "zod";

// Enum values
const roleSchema = z.enum(["admin", "user", "moderator"]);

// Arrays
const tagsSchema = z.array(z.string()).min(1).max(5);

// Nested objects
const addressSchema = z.object({
    street: z.string(),
    city: z.string(),
    zip: z.string().regex(/^\d{5}$/),
});

// Union types (one or the other)
const idSchema = z.union([z.string().uuid(), z.number().int()]);

// Refinement (custom validation)
const passwordSchema = z
    .string()
    .min(8)
    .refine(
        (val) => /[A-Z]/.test(val) && /[0-9]/.test(val),
        { message: "Must contain uppercase letter and number" }
    );

// Transform (change the value)
const trimmedString = z.string().trim().toLowerCase();

// Coerce (convert types)
const numericId = z.coerce.number().int().positive();
// "42" → 42, "abc" → error
```

---

## Organizing Schemas

**src/schemas/posts.js:**

```javascript
import { z } from "zod";

export const createPostSchema = z.object({
    title: z.string().min(1).max(200),
    content: z.string().min(1).max(10000),
    published: z.boolean().default(false),
    tags: z.array(z.string().max(30)).max(10).optional(),
});

export const updatePostSchema = createPostSchema.partial();
// .partial() makes all fields optional

export const postQuerySchema = z.object({
    page: z.coerce.number().int().positive().default(1),
    limit: z.coerce.number().int().min(1).max(100).default(10),
    search: z.string().max(100).optional(),
    published: z
        .string()
        .transform(val => val === "true")
        .optional(),
});
```

**src/schemas/auth.js:**

```javascript
import { z } from "zod";

export const registerSchema = z.object({
    email: z.string().email(),
    name: z.string().min(2).max(50),
    password: z.string().min(8).max(100),
});

export const loginSchema = z.object({
    email: z.string().email(),
    password: z.string().min(1, "Password is required"),
});
```

---

## Error Response Example

When validation fails, the user gets a clear response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "title", "message": "String must contain at least 1 character(s)" },
      { "field": "email", "message": "Invalid email" },
      { "field": "password", "message": "Must contain uppercase letter and number" }
    ]
  }
}
```

---

## Summary

- Always validate user input — never trust the client
- Zod defines schemas that validate data shape and values
- `safeParse()` returns success/error without throwing
- Create a reusable `validate()` middleware
- Use `.partial()` for update schemas (all fields optional)
- `z.coerce` converts strings to numbers (useful for query params)
- Organize schemas in a `src/schemas/` folder

---

**Next:** [5.7 Project: Blog API →](05-07-Project-Blog-API)
