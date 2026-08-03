# 5.3 Middleware

## What is Middleware?

Middleware functions are the building blocks of Express. They run between receiving a request and sending a response — forming a **pipeline** that each request flows through.

> **Note:** Middleware is a concept that confuses many beginners. Think of it like airport security — your request (passenger) goes through multiple checkpoints (middleware) before reaching the gate (route handler). Each checkpoint can inspect, modify, or reject the request.

> **Video:** [Express Middleware Explained](https://www.youtube.com/watch?v=lY6icfhap2o) — Web Dev Simplified

```
Request → [Middleware 1] → [Middleware 2] → [Route Handler] → Response
```

Each middleware can:
- Execute code
- Modify the request/response objects
- End the request-response cycle
- Call the next middleware with `next()`

---

## Basic Middleware Structure

```javascript
const myMiddleware = (req, res, next) => {
    // Do something
    console.log(`${req.method} ${req.path}`);
    // Pass to next middleware
    next();
};
```

If you don't call `next()`, the request hangs (no response is sent).

---

## Application-Level Middleware

Applied to every request:

```javascript
import express from "express";
const app = express();

// Built-in middleware
app.use(express.json());        // Parse JSON bodies
app.use(express.urlencoded({ extended: true })); // Parse form data

// Custom logging middleware
app.use((req, res, next) => {
    const start = Date.now();
    console.log(`→ ${req.method} ${req.path}`);

    res.on("finish", () => {
        const duration = Date.now() - start;
        console.log(`← ${req.method} ${req.path} ${res.statusCode} (${duration}ms)`);
    });

    next();
});
```

---

## Route-Level Middleware

Applied to specific routes:

```javascript
const requireAuth = (req, res, next) => {
    const token = req.headers.authorization;
    if (!token) {
        return res.status(401).json({ error: { message: "Authentication required" } });
    }
    // Verify token (simplified)
    req.user = { id: 1, name: "Alice" };
    next();
};

// Only this route requires auth
app.get("/api/profile", requireAuth, (req, res) => {
    res.json({ user: req.user });
});

// Or apply to a whole router
router.use(requireAuth); // All routes in this router require auth
```

---

## Error-Handling Middleware

Has **four** parameters (error-first):

```javascript
// Must be defined AFTER all routes
app.use((err, req, res, next) => {
    console.error(err.stack);

    const statusCode = err.statusCode || 500;
    const message = err.message || "Internal Server Error";

    res.status(statusCode).json({
        error: {
            code: err.code || "INTERNAL_ERROR",
            message: statusCode === 500 ? "Something went wrong" : message,
        },
    });
});
```

Trigger it by passing an error to `next()`:

```javascript
app.get("/api/posts/:id", (req, res, next) => {
    try {
        const post = findPost(req.params.id);
        if (!post) {
            const error = new Error("Post not found");
            error.statusCode = 404;
            error.code = "NOT_FOUND";
            throw error;
        }
        res.json({ data: post });
    } catch (error) {
        next(error); // Passes to error middleware
    }
});
```

### Custom Error Class

```javascript
// src/utils/errors.js
export class AppError extends Error {
    constructor(message, statusCode, code) {
        super(message);
        this.statusCode = statusCode;
        this.code = code;
    }
}

export class NotFoundError extends AppError {
    constructor(resource = "Resource") {
        super(`${resource} not found`, 404, "NOT_FOUND");
    }
}

export class ValidationError extends AppError {
    constructor(message = "Validation failed", details = []) {
        super(message, 400, "VALIDATION_ERROR");
        this.details = details;
    }
}
```

---

## Essential Third-Party Middleware

### CORS

Allows your API to be called from different domains (essential for frontend apps):

```bash
npm install cors
```

```javascript
import cors from "cors";

// Allow all origins (development)
app.use(cors());

// Allow specific origins (production)
app.use(cors({
    origin: ["http://localhost:5173", "https://myapp.com"],
    methods: ["GET", "POST", "PUT", "DELETE"],
    credentials: true,
}));
```

### Helmet

Sets security HTTP headers:

```bash
npm install helmet
```

```javascript
import helmet from "helmet";
app.use(helmet());
```

### Morgan

HTTP request logging:

```bash
npm install morgan
```

```javascript
import morgan from "morgan";
app.use(morgan("dev"));  // Colored output: GET /api/posts 200 5ms
```

### Rate Limiting

Prevent abuse:

```bash
npm install express-rate-limit
```

```javascript
import rateLimit from "express-rate-limit";

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100,                  // 100 requests per window
    message: { error: { message: "Too many requests, try again later" } },
});

app.use("/api/", limiter);
```

---

## Complete Middleware Setup

```javascript
import express from "express";
import cors from "cors";
import helmet from "helmet";
import morgan from "morgan";

const app = express();

// Security
app.use(helmet());
app.use(cors());

// Logging
app.use(morgan("dev"));

// Body parsing
app.use(express.json({ limit: "10mb" }));

// Routes
app.use("/api/posts", postsRouter);
app.use("/api/users", usersRouter);

// 404 handler (after all routes)
app.use((req, res) => {
    res.status(404).json({
        error: { code: "NOT_FOUND", message: `Route ${req.method} ${req.path} not found` },
    });
});

// Error handler (always last)
app.use((err, req, res, next) => {
    console.error(err);
    res.status(err.statusCode || 500).json({
        error: {
            code: err.code || "INTERNAL_ERROR",
            message: err.statusCode ? err.message : "Something went wrong",
            ...(process.env.NODE_ENV === "development" && { stack: err.stack }),
        },
    });
});

export default app;
```

---

## Summary

- Middleware functions run in order between request and response
- Call `next()` to pass to the next middleware
- Error middleware has 4 params: `(err, req, res, next)`
- Essential packages: `cors`, `helmet`, `morgan`, `express-rate-limit`
- Always have a 404 handler and error handler at the end
- Custom error classes make error handling consistent

---

**Next:** [5.4 Database with Prisma →](05-04-Database-with-Prisma)
