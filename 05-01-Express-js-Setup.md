# 5.1 Express.js Setup

## What is Express.js?

**Express.js** is a minimal, flexible web framework for Node.js. It makes building web servers and APIs straightforward.

Without Express, creating an HTTP server in Node.js requires a lot of boilerplate. Express simplifies:
- Routing (mapping URLs to functions)
- Request/response handling
- Middleware (reusable processing steps)
- Error handling

Express is the most popular Node.js framework — used by companies like Uber, IBM, and Accenture.

> **Video:** [Express.js Full Course](https://www.youtube.com/watch?v=nH9E25nkk3I) — freeCodeCamp

> **Video:** [Express.js in 100 Seconds](https://www.youtube.com/watch?v=SccSCuHhOw0) — Fireship

---

## Setup

```bash
cd ~/projects/bootcamp
mkdir -p section-05-express/blog-api
cd section-05-express/blog-api
npm init -y
```

Add `"type": "module"` to package.json.

Install Express:

```bash
npm install express
npm install -D nodemon
```

Update `package.json` scripts:

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js"
  }
}
```

Create the project structure:

```bash
mkdir -p src/routes src/middleware src/controllers
touch src/index.js
```

---

## Your First Server

**src/index.js:**

```javascript
import express from "express";

const app = express();
const PORT = process.env.PORT || 3000;

// Parse JSON request bodies
app.use(express.json());

// Your first route
app.get("/", (req, res) => {
    res.json({ message: "Welcome to the Blog API" });
});

// Health check endpoint
app.get("/health", (req, res) => {
    res.json({ status: "ok", timestamp: new Date().toISOString() });
});

// Start the server
app.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

Start it:

```bash
npm run dev
```

Test it:
- Open browser: http://localhost:3000
- Or use curl: `curl http://localhost:3000`
- Or use VS Code Thunder Client extension

---

## Understanding Request and Response

### The Request Object (req)

Contains information about the incoming request:

```javascript
app.get("/users/:id", (req, res) => {
    console.log(req.method);      // "GET"
    console.log(req.path);        // "/users/42"
    console.log(req.params.id);   // "42" (URL parameter)
    console.log(req.query);       // { sort: "name" } from ?sort=name
    console.log(req.headers);     // Request headers
    console.log(req.body);        // POST/PUT body (parsed JSON)
});
```

### The Response Object (res)

Used to send data back:

```javascript
app.get("/example", (req, res) => {
    // Send JSON (most common for APIs)
    res.json({ message: "Hello" });

    // Send with specific status code
    res.status(201).json({ id: 1, name: "Created" });

    // Send plain text
    res.send("Hello World");

    // Send status only
    res.sendStatus(204); // No Content
});
```

---

## Route Parameters

Dynamic parts of the URL:

```javascript
// Single parameter
app.get("/users/:id", (req, res) => {
    const userId = req.params.id;
    res.json({ userId });
});
// GET /users/42 → { userId: "42" }

// Multiple parameters
app.get("/posts/:postId/comments/:commentId", (req, res) => {
    const { postId, commentId } = req.params;
    res.json({ postId, commentId });
});
// GET /posts/5/comments/12 → { postId: "5", commentId: "12" }
```

## Query Parameters

Optional parameters after `?`:

```javascript
app.get("/search", (req, res) => {
    const { q, page = 1, limit = 10 } = req.query;
    res.json({ query: q, page, limit });
});
// GET /search?q=javascript&page=2 → { query: "javascript", page: "2", limit: 10 }
```

---

## Route Organization

As your app grows, split routes into separate files:

**src/routes/posts.js:**

```javascript
import { Router } from "express";

const router = Router();

router.get("/", (req, res) => {
    res.json({ posts: [] });
});

router.get("/:id", (req, res) => {
    res.json({ post: { id: req.params.id } });
});

router.post("/", (req, res) => {
    res.status(201).json({ post: req.body });
});

export default router;
```

**src/index.js:**

```javascript
import express from "express";
import postsRouter from "./routes/posts.js";

const app = express();
app.use(express.json());

// Mount the router
app.use("/api/posts", postsRouter);

app.listen(3000, () => console.log("Server running on port 3000"));
```

Now:
- `GET /api/posts` → lists posts
- `GET /api/posts/5` → gets post #5
- `POST /api/posts` → creates a post

---

## Project Structure

```
blog-api/
├── src/
│   ├── index.js          (entry point, app setup)
│   ├── routes/
│   │   ├── posts.js      (post routes)
│   │   └── users.js      (user routes)
│   ├── controllers/
│   │   ├── posts.js      (post logic)
│   │   └── users.js      (user logic)
│   ├── middleware/
│   │   ├── auth.js       (authentication)
│   │   └── validate.js   (input validation)
│   └── utils/
│       └── errors.js     (error helpers)
├── .env
├── .env.example
├── .gitignore
├── package.json
└── package-lock.json
```

---

## Testing with curl

```bash
# GET request
curl http://localhost:3000/api/posts

# POST request with JSON body
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "My Post", "content": "Hello world"}'

# PUT request
curl -X PUT http://localhost:3000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Title"}'

# DELETE request
curl -X DELETE http://localhost:3000/api/posts/1
```

Or use the **Thunder Client** extension in VS Code for a visual interface.

---

## Summary

- Express simplifies building HTTP servers in Node.js
- `app.get()`, `app.post()`, `app.put()`, `app.delete()` define routes
- `req.params` for URL parameters, `req.query` for query strings, `req.body` for POST data
- `res.json()` sends JSON responses with appropriate headers
- Use `Router()` to organize routes into separate files
- `node --watch` auto-restarts on file changes

---

**Next:** [5.2 REST API Design →](05-02-REST-API-Design)
