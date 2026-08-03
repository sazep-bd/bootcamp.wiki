# 5.5 Authentication with JWT

## What is Authentication?

**Authentication** = Verifying *who* someone is (login)
**Authorization** = Verifying what they're *allowed* to do (permissions)

---

## How JWT Works

**JWT** (JSON Web Token) is a standard for securely transmitting information as a compact token.

> **Video:** [JWT Authentication Tutorial](https://www.youtube.com/watch?v=mbsmsi7l3r4) — Web Dev Simplified

> **Video:** [Session vs Token Authentication in 100 Seconds](https://www.youtube.com/watch?v=UBUNrFtufWo) — Fireship

> **Note:** There are two main approaches to authentication: **session-based** (server stores login state in memory/database) and **token-based** (client stores a signed token). JWT is token-based — the server doesn't remember who's logged in. It just verifies the token's signature. This makes JWT ideal for APIs consumed by mobile apps and SPAs.

### The Flow

```
1. User sends email + password to /api/auth/login
2. Server verifies credentials against database
3. Server creates a JWT containing user info
4. Server sends JWT back to client
5. Client stores JWT and sends it with every request
6. Server verifies JWT on protected routes
```

### JWT Structure

A JWT has three parts separated by dots:

```
eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MSwibmFtZSI6IkFsaWNlIn0.signature
└────── Header ──────┘ └──────── Payload ───────────┘ └─ Sig ─┘
```

- **Header**: Algorithm used
- **Payload**: The data (user ID, role, etc.)
- **Signature**: Proves the token hasn't been tampered with

---

## Setup

```bash
npm install jsonwebtoken bcrypt
```

---

## Password Hashing with bcrypt

**Never store passwords in plain text.** Always hash them:

```javascript
import bcrypt from "bcrypt";

// Hash a password (when user registers)
const hashPassword = async (password) => {
    const saltRounds = 12;
    return await bcrypt.hash(password, saltRounds);
};

// Verify a password (when user logs in)
const verifyPassword = async (password, hash) => {
    return await bcrypt.compare(password, hash);
};
```

---

## Auth Routes

**src/routes/auth.js:**

```javascript
import { Router } from "express";
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";
import prisma from "../lib/prisma.js";

const router = Router();
const JWT_SECRET = process.env.JWT_SECRET || "change-this-in-production";
const JWT_EXPIRES_IN = "7d";

// REGISTER
router.post("/register", async (req, res, next) => {
    try {
        const { email, name, password } = req.body;

        // Check if user already exists
        const existing = await prisma.user.findUnique({ where: { email } });
        if (existing) {
            return res.status(409).json({
                error: { code: "CONFLICT", message: "Email already registered" },
            });
        }

        // Hash password
        const hashedPassword = await bcrypt.hash(password, 12);

        // Create user
        const user = await prisma.user.create({
            data: { email, name, password: hashedPassword },
            select: { id: true, email: true, name: true, createdAt: true },
        });

        // Generate token
        const token = jwt.sign(
            { userId: user.id, email: user.email },
            JWT_SECRET,
            { expiresIn: JWT_EXPIRES_IN }
        );

        res.status(201).json({ data: { user, token } });
    } catch (error) {
        next(error);
    }
});

// LOGIN
router.post("/login", async (req, res, next) => {
    try {
        const { email, password } = req.body;

        // Find user
        const user = await prisma.user.findUnique({ where: { email } });
        if (!user) {
            return res.status(401).json({
                error: { code: "INVALID_CREDENTIALS", message: "Invalid email or password" },
            });
        }

        // Verify password
        const isValid = await bcrypt.compare(password, user.password);
        if (!isValid) {
            return res.status(401).json({
                error: { code: "INVALID_CREDENTIALS", message: "Invalid email or password" },
            });
        }

        // Generate token
        const token = jwt.sign(
            { userId: user.id, email: user.email },
            JWT_SECRET,
            { expiresIn: JWT_EXPIRES_IN }
        );

        res.json({
            data: {
                user: { id: user.id, email: user.email, name: user.name },
                token,
            },
        });
    } catch (error) {
        next(error);
    }
});

// GET CURRENT USER
router.get("/me", async (req, res, next) => {
    try {
        const token = req.headers.authorization?.replace("Bearer ", "");
        if (!token) {
            return res.status(401).json({ error: { message: "No token provided" } });
        }

        const payload = jwt.verify(token, JWT_SECRET);
        const user = await prisma.user.findUnique({
            where: { id: payload.userId },
            select: { id: true, email: true, name: true, createdAt: true },
        });

        res.json({ data: user });
    } catch (error) {
        return res.status(401).json({ error: { message: "Invalid token" } });
    }
});

export default router;
```

---

## Auth Middleware

**src/middleware/auth.js:**

```javascript
import jwt from "jsonwebtoken";

const JWT_SECRET = process.env.JWT_SECRET || "change-this-in-production";

export const authenticate = (req, res, next) => {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
        return res.status(401).json({
            error: { code: "UNAUTHORIZED", message: "Authentication required" },
        });
    }

    const token = authHeader.split(" ")[1];

    try {
        const payload = jwt.verify(token, JWT_SECRET);
        req.user = { id: payload.userId, email: payload.email };
        next();
    } catch (error) {
        return res.status(401).json({
            error: { code: "INVALID_TOKEN", message: "Invalid or expired token" },
        });
    }
};
```

### Using the Middleware

```javascript
import { authenticate } from "../middleware/auth.js";

// Protected route — only logged-in users
router.post("/", authenticate, async (req, res, next) => {
    // req.user is available here
    const post = await prisma.post.create({
        data: {
            title: req.body.title,
            content: req.body.content,
            authorId: req.user.id, // From the JWT
        },
    });
    res.status(201).json({ data: post });
});
```

---

## Client Usage

### Register

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","name":"Alice","password":"secure123"}'
```

### Login

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"secure123"}'
```

### Use the Token

```bash
curl http://localhost:3000/api/posts \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```

---

## Security Best Practices

1. **Hash passwords** with bcrypt (salt rounds 12+)
2. **JWT secret** must be long and random in production
3. **Token expiry** — don't make tokens last forever
4. **Don't store sensitive data** in the JWT payload
5. **Same error message** for wrong email AND wrong password (prevents enumeration)
6. **HTTPS** in production (tokens are readable otherwise)
7. **Rate limit** login attempts

---

## Summary

- JWT enables stateless authentication
- bcrypt hashes passwords securely
- Auth middleware extracts and verifies tokens
- Protected routes require `authenticate` middleware
- Tokens are sent in the `Authorization: Bearer <token>` header
- Never store plain passwords; always hash with bcrypt

---

**Next:** [5.6 Input Validation with Zod →](05-06-Input-Validation-with-Zod)
