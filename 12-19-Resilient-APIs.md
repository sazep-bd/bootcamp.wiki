# 12.19 Resilient APIs: Retries, Idempotency, and Stateless Design

## Why This Matters

Production APIs face transient failures constantly — network blips, overloaded services returning 503s, DNS timeouts, and cold starts. A resilient API handles these gracefully instead of failing on the first hiccup. These three patterns (retries, idempotency, stateless design) work together to make your services reliable at scale.

> **Video:** [Exponential Backoff and Jitter](https://www.youtube.com/watch?v=pKLMjIdi1dY) — AWS Architecture Blog

> **Video:** [Idempotency — What It Means and Why It Matters](https://www.youtube.com/watch?v=4OuaONkZw1I) — Hussein Nasser

> **Video:** [Stateless vs Stateful](https://www.youtube.com/watch?v=nFPzI_Qg3FU) — ByteByteGo

---

## Section 1: Retries with Exponential Backoff

### Why Retries Matter

Transient failures are temporary — they resolve themselves within seconds. Without retries, a single network blip causes a user-visible error even though the downstream service was fine 500ms later.

Common transient failures:
- **Network blips** — TCP connection reset, DNS timeout
- **503 Service Unavailable** — server is temporarily overloaded
- **504 Gateway Timeout** — upstream took too long
- **429 Too Many Requests** — rate limited (retry after cooldown)

### What to Retry vs What NOT to Retry

| Retry (transient) | Do NOT retry (permanent) |
|-------------------|--------------------------|
| 500, 502, 503, 504 | 400 Bad Request |
| Network errors (ECONNRESET, ETIMEDOUT) | 401 Unauthorized |
| DNS resolution failures | 403 Forbidden |
| 429 (with backoff) | 404 Not Found |
| Connection refused (service restarting) | 422 Validation Error |

> **Note:** Never retry 4xx errors. They indicate a client mistake — retrying won't fix bad input or missing auth. You'll just waste resources and potentially trigger rate limits.

### Simple Retry Loop

```typescript
async function fetchWithRetry(url: string, maxAttempts = 3): Promise<Response> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      const response = await fetch(url);

      if (response.status >= 500) {
        throw new Error(`Server error: ${response.status}`);
      }

      return response;
    } catch (error) {
      if (attempt === maxAttempts) throw error;
      console.log(`Attempt ${attempt} failed, retrying...`);
      await new Promise((resolve) => setTimeout(resolve, 1000));
    }
  }
  throw new Error("Unreachable");
}
```

Problem: all retries happen at fixed 1-second intervals. If 1000 clients fail simultaneously, they all retry at the same time — overwhelming the recovering server.

### Exponential Backoff

Instead of fixed delays, increase the wait time exponentially:

```
delay = baseDelay * 2^attempt

Attempt 1: 1s * 2^0 = 1s
Attempt 2: 1s * 2^1 = 2s
Attempt 3: 1s * 2^2 = 4s
Attempt 4: 1s * 2^3 = 8s
Attempt 5: 1s * 2^4 = 16s
```

This gives the downstream service progressively more time to recover.

### Jitter: Preventing Thundering Herd

Even with exponential backoff, if 1000 clients all start retrying at the same moment, they'll hit the server in synchronized waves (1s, 2s, 4s...). **Jitter** adds randomness to spread retries across time:

```typescript
// Full jitter: random delay between 0 and the calculated backoff
const jitteredDelay = Math.random() * baseDelay * Math.pow(2, attempt);

// Equal jitter: half fixed + half random
const halfDelay = (baseDelay * Math.pow(2, attempt)) / 2;
const jitteredDelay = halfDelay + Math.random() * halfDelay;
```

### Full Implementation: Generic Retry Utility

```typescript
interface RetryOptions {
  maxAttempts: number;
  baseDelay: number;       // milliseconds
  maxDelay: number;        // cap the delay
  backoffMultiplier: number;
  jitter: boolean;
  retryableErrors?: (error: unknown) => boolean;
}

const DEFAULT_OPTIONS: RetryOptions = {
  maxAttempts: 5,
  baseDelay: 1000,
  maxDelay: 30000,
  backoffMultiplier: 2,
  jitter: true,
};

class RetryError extends Error {
  constructor(
    message: string,
    public readonly attempts: number,
    public readonly lastError: unknown
  ) {
    super(message);
    this.name = "RetryError";
  }
}

async function withRetry<T>(
  fn: () => Promise<T>,
  options: Partial<RetryOptions> = {}
): Promise<T> {
  const opts = { ...DEFAULT_OPTIONS, ...options };

  for (let attempt = 1; attempt <= opts.maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      // Check if this error is retryable
      if (opts.retryableErrors && !opts.retryableErrors(error)) {
        throw error; // Don't retry non-retryable errors
      }

      if (attempt === opts.maxAttempts) {
        throw new RetryError(
          `Failed after ${opts.maxAttempts} attempts`,
          attempt,
          error
        );
      }

      // Calculate delay with exponential backoff
      let delay = opts.baseDelay * Math.pow(opts.backoffMultiplier, attempt - 1);
      delay = Math.min(delay, opts.maxDelay); // Cap at maxDelay

      // Add jitter
      if (opts.jitter) {
        delay = Math.random() * delay;
      }

      console.log(
        `Attempt ${attempt}/${opts.maxAttempts} failed. Retrying in ${Math.round(delay)}ms...`
      );
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw new Error("Unreachable");
}
```

**Usage:**

```typescript
// Retry an API call
const data = await withRetry(
  () => fetch("https://api.example.com/data").then((r) => {
    if (r.status >= 500) throw new Error(`Server error: ${r.status}`);
    if (r.status >= 400) {
      const err = new Error(`Client error: ${r.status}`);
      (err as any).status = r.status;
      throw err;
    }
    return r.json();
  }),
  {
    maxAttempts: 4,
    baseDelay: 1000,
    retryableErrors: (error) => {
      // Don't retry 4xx errors
      if (error instanceof Error && (error as any).status >= 400 && (error as any).status < 500) {
        return false;
      }
      return true;
    },
  }
);
```

### Using with Axios: axios-retry

```bash
npm install axios axios-retry
```

```typescript
import axios from "axios";
import axiosRetry from "axios-retry";

const client = axios.create({
  baseURL: "https://api.example.com",
  timeout: 5000,
});

// Configure retry globally on this instance
axiosRetry(client, {
  retries: 3,
  retryDelay: axiosRetry.exponentialDelay, // Built-in exponential backoff with jitter
  retryCondition: (error) => {
    // Retry on network errors + 5xx responses
    return (
      axiosRetry.isNetworkOrIdempotentRequestError(error) ||
      (error.response?.status ?? 0) >= 500
    );
  },
  onRetry: (retryCount, error) => {
    console.log(`Retry attempt ${retryCount} for: ${error.message}`);
  },
});

// All requests through this client automatically retry
const response = await client.get("/users");
```

### Using with fetch: Custom Wrapper

```typescript
interface FetchRetryOptions {
  maxAttempts?: number;
  baseDelay?: number;
  retryOn?: number[]; // HTTP status codes to retry
}

async function fetchWithRetry(
  url: string,
  init?: RequestInit,
  options: FetchRetryOptions = {}
): Promise<Response> {
  const { maxAttempts = 3, baseDelay = 1000, retryOn = [500, 502, 503, 504, 429] } = options;

  return withRetry(
    async () => {
      const response = await fetch(url, init);

      if (retryOn.includes(response.status)) {
        // Check for Retry-After header (rate limiting)
        const retryAfter = response.headers.get("Retry-After");
        if (retryAfter) {
          const waitMs = parseInt(retryAfter) * 1000;
          await new Promise((resolve) => setTimeout(resolve, waitMs));
        }
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      return response;
    },
    { maxAttempts, baseDelay }
  );
}

// Usage
const response = await fetchWithRetry("https://api.example.com/data", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "test" }),
});
```

### Circuit Breaker Pattern (Brief Overview)

When retries aren't enough — if a service is truly down, retrying just wastes time and adds load. A **circuit breaker** stops calling entirely after too many failures:

```
CLOSED (normal) → failures exceed threshold → OPEN (reject immediately)
                                                   ↓
                                              wait timeout
                                                   ↓
                                            HALF-OPEN (try one request)
                                                   ↓
                                         success → CLOSED | failure → OPEN
```

```typescript
class CircuitBreaker {
  private failures = 0;
  private lastFailureTime = 0;
  private state: "closed" | "open" | "half-open" = "closed";

  constructor(
    private threshold: number = 5,
    private resetTimeout: number = 30000
  ) {}

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === "open") {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = "half-open";
      } else {
        throw new Error("Circuit breaker is OPEN — request rejected");
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess(): void {
    this.failures = 0;
    this.state = "closed";
  }

  private onFailure(): void {
    this.failures++;
    this.lastFailureTime = Date.now();
    if (this.failures >= this.threshold) {
      this.state = "open";
    }
  }
}

// Usage
const breaker = new CircuitBreaker(5, 30000);
const data = await breaker.call(() => fetchWithRetry("https://api.example.com/data"));
```

> **Note:** For production use, consider the `opossum` library which provides a full-featured circuit breaker implementation for Node.js.

---

## Section 2: Idempotency

### What Idempotency Means

An operation is **idempotent** if performing it multiple times has the same effect as performing it once.

Real-world analogy: pressing an elevator button. The first press calls the elevator. Pressing it 5 more times doesn't call 5 elevators — same result regardless of how many times you press.

### Why It's Critical

Consider this scenario:
1. Client sends `POST /payments` to charge $50
2. Server processes the payment successfully
3. Network drops before the response reaches the client
4. Client doesn't know if it worked → retries the same request
5. **Without idempotency:** Customer gets charged $100 (double charge!)
6. **With idempotency:** Server recognizes the duplicate → returns the original result

### HTTP Methods and Idempotency

| Method | Naturally Idempotent? | Why |
|--------|----------------------|-----|
| GET | ✅ Yes | Reading data doesn't change anything |
| PUT | ✅ Yes | "Set X to 5" — doing it twice still results in 5 |
| DELETE | ✅ Yes | "Delete item 42" — second call finds nothing to delete |
| PATCH | ⚠️ Depends | "Set name to Bob" = idempotent; "increment count" = NOT |
| POST | ❌ No | "Create order" — doing it twice creates two orders |

> **Note:** POST is the problematic one. It's used for creation and side effects — the exact operations where duplicates cause real damage (double payments, duplicate orders, extra emails sent).

### Idempotency Keys

The standard pattern: the **client** generates a unique key per logical operation and sends it with the request. The **server** checks if that key was already processed.

```
Client → POST /payments
         Headers: Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
         Body: { "amount": 50, "currency": "USD" }

Server → Check: have I seen key 550e8400...?
         No → Process payment, store result with key, return response
         Yes → Return stored response (don't re-execute)
```

### Implementation Flow

```
1. Client generates UUID for each unique operation
2. Client sends request with Idempotency-Key header
3. Server receives request:
   a. Look up key in storage (Redis or DB)
   b. If key exists AND is completed → return cached response
   c. If key exists AND is in-progress → return 409 Conflict
   d. If key doesn't exist → mark as in-progress, execute, store result
4. Client receives response (even if it was a retry)
```

### Full Express Middleware Implementation

```typescript
import { Request, Response, NextFunction } from "express";
import { createClient } from "redis";

interface StoredResponse {
  status: number;
  body: unknown;
  headers: Record<string, string>;
  completedAt: string;
}

interface IdempotencyRecord {
  state: "processing" | "completed";
  response?: StoredResponse;
  createdAt: string;
}

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

const IDEMPOTENCY_TTL = 24 * 60 * 60; // 24 hours

export function idempotencyMiddleware() {
  return async (req: Request, res: Response, next: NextFunction) => {
    // Only apply to POST requests (GET, PUT, DELETE are already idempotent)
    if (req.method !== "POST") return next();

    const idempotencyKey = req.headers["idempotency-key"] as string | undefined;

    // If no key provided, proceed normally (no idempotency protection)
    if (!idempotencyKey) return next();

    const redisKey = `idempotency:${req.path}:${idempotencyKey}`;

    // Try to claim this key (atomic check-and-set)
    const existing = await redis.get(redisKey);

    if (existing) {
      const record: IdempotencyRecord = JSON.parse(existing);

      if (record.state === "processing") {
        // Another request with this key is currently being processed
        res.status(409).json({
          error: "Conflict",
          message: "A request with this idempotency key is already being processed",
        });
        return;
      }

      if (record.state === "completed" && record.response) {
        // Already processed — return cached response
        res.status(record.response.status).json(record.response.body);
        return;
      }
    }

    // Mark as processing (with short TTL in case server crashes mid-request)
    const processingRecord: IdempotencyRecord = {
      state: "processing",
      createdAt: new Date().toISOString(),
    };
    await redis.setEx(redisKey, 60, JSON.stringify(processingRecord)); // 60s processing lock

    // Intercept the response to capture it
    const originalJson = res.json.bind(res);
    res.json = function (body: unknown) {
      // Store the completed response
      const completedRecord: IdempotencyRecord = {
        state: "completed",
        response: {
          status: res.statusCode,
          body,
          headers: {},
          completedAt: new Date().toISOString(),
        },
        createdAt: processingRecord.createdAt,
      };

      // Store with longer TTL (24 hours)
      redis.setEx(redisKey, IDEMPOTENCY_TTL, JSON.stringify(completedRecord));

      return originalJson(body);
    };

    next();
  };
}
```

**Using the middleware:**

```typescript
import express from "express";
import { idempotencyMiddleware } from "./middleware/idempotency";

const app = express();
app.use(express.json());
app.use(idempotencyMiddleware());

app.post("/api/payments", async (req, res) => {
  const { amount, currency, recipientId } = req.body;

  // This logic only executes ONCE per idempotency key
  const payment = await processPayment({ amount, currency, recipientId });

  res.status(201).json({
    id: payment.id,
    amount: payment.amount,
    status: "completed",
  });
});
```

**Client-side usage:**

```typescript
import { v4 as uuidv4 } from "uuid";

async function createPayment(amount: number, currency: string) {
  const idempotencyKey = uuidv4(); // Generate once per logical operation

  // Safe to retry — same key = same result
  const response = await fetchWithRetry(
    "https://api.example.com/api/payments",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Idempotency-Key": idempotencyKey, // Same key on retries!
      },
      body: JSON.stringify({ amount, currency }),
    },
    { maxAttempts: 3 }
  );

  return response.json();
}
```

### Stripe's Idempotency Pattern

Stripe is the gold standard for idempotency implementation. Their pattern:

1. Client sends `Idempotency-Key` header with every POST request
2. Key is scoped to the API key (different users can use the same key safely)
3. Results are cached for 24 hours
4. Keys are only valid for the same endpoint + method + parameters
5. If you replay with different parameters, Stripe returns a 422 error

```typescript
// Stripe SDK handles this automatically
const stripe = require("stripe")("sk_test_...");

const paymentIntent = await stripe.paymentIntents.create(
  { amount: 2000, currency: "usd" },
  { idempotencyKey: "unique-order-id-12345" }
);
```

### Storage Options

| Storage | Pros | Cons |
|---------|------|------|
| **Redis** (recommended) | Fast, TTL built-in, atomic operations | Requires Redis infrastructure |
| **Database table** | No extra infrastructure, durable | Slower, need cleanup job for old keys |
| **In-memory Map** | Simple, zero dependencies | Lost on restart, doesn't scale horizontally |

### Race Conditions: Preventing Double Execution

What if two identical requests arrive simultaneously?

**Solution 1: Redis SETNX (atomic)**

```typescript
// SETNX = "SET if Not eXists" — only one request wins
const acquired = await redis.set(redisKey, "processing", { NX: true, EX: 60 });

if (!acquired) {
  // Another request already claimed this key
  return res.status(409).json({ error: "Duplicate request in progress" });
}
```

**Solution 2: Database unique constraint**

```sql
CREATE TABLE idempotency_keys (
  key VARCHAR(255) PRIMARY KEY,
  endpoint VARCHAR(255) NOT NULL,
  response JSONB,
  state VARCHAR(20) DEFAULT 'processing',
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP DEFAULT NOW() + INTERVAL '24 hours'
);

-- Insert attempt — fails with conflict if key already exists
INSERT INTO idempotency_keys (key, endpoint)
VALUES ($1, $2)
ON CONFLICT (key) DO NOTHING
RETURNING *;
```

---

## Section 3: Stateless API Services

### What Stateless Means

A **stateless** API treats every request as independent. The server doesn't remember anything about previous requests — each request carries ALL the information needed to process it (authentication token, user context, request data).

```
Stateful:  "I know who you are because I remember your session from 5 minutes ago"
Stateless: "I know who you are because you sent me a valid JWT with every request"
```

### Why Stateless?

| Benefit | Explanation |
|---------|-------------|
| **Horizontal scaling** | Add/remove instances freely — any instance handles any request |
| **No sticky sessions** | Load balancer can round-robin without worrying about session affinity |
| **Serverless compatible** | Lambda/Cloud Functions have no persistent memory between invocations |
| **Easy deployments** | Kill and replace instances anytime — no state to preserve |
| **Fault tolerant** | Instance crashes? Others pick up the load immediately |
| **Simple load balancing** | No need for session affinity — all instances are interchangeable |

### Stateful vs Stateless Comparison

| Aspect | Stateful (avoid) | Stateless (goal) |
|--------|-----------------|------------------|
| Auth | `const sessions = {}` in memory | JWT token in every request |
| Shopping cart | Stored in server memory | Stored in Redis or database |
| File uploads | Buffered in server memory | Stream directly to S3 |
| Rate limits | Counter in process memory | Redis counter (shared) |
| Cache | In-process Map/Object | Redis/Memcached (external) |
| Scaling | Need sticky sessions, complex | Add instances, done |
| Deploy | Drain connections, careful rollout | Kill and replace anytime |
| Failure | Lost sessions, angry users | Another instance serves immediately |

### What NOT to Store in Process Memory

```typescript
// ❌ STATEFUL — breaks when you scale to 2+ instances
const sessions: Record<string, UserSession> = {};
const shoppingCarts: Record<string, CartItem[]> = {};
const rateLimits: Record<string, number> = {};
const cache: Record<string, CachedData> = {};
let uploadProgress: Record<string, number> = {};

// ✅ STATELESS — all state in external stores
// Sessions → JWT (self-contained) or Redis
// Shopping carts → Redis or database
// Rate limits → Redis (shared counter)
// Cache → Redis/Memcached
// File uploads → S3 presigned URLs (client uploads directly)
```

### Pattern: Extract All State to External Stores

| State Type | Stateful (in-process) | Stateless (external) |
|------------|----------------------|---------------------|
| Authentication | `sessions[sessionId]` | JWT (self-contained token) |
| Sessions | In-memory object | Redis with TTL |
| Caching | `Map` or plain object | Redis / Memcached |
| File storage | Local filesystem | S3 / Cloud Storage |
| Job queues | In-memory array | BullMQ / SQS / RabbitMQ |
| Rate limiting | Counter variable | Redis INCR with EXPIRE |
| WebSocket state | In-memory connections map | Redis Pub/Sub + adapter |

### Converting Stateful to Stateless: Before/After

**❌ BEFORE — Stateful Express App:**

```typescript
import express from "express";
import { v4 as uuidv4 } from "uuid";

const app = express();
app.use(express.json());

// ❌ State stored in process memory — lost on restart, breaks with multiple instances
const sessions: Record<string, { userId: string; email: string; createdAt: number }> = {};
const rateLimits: Record<string, { count: number; resetAt: number }> = {};

app.post("/login", (req, res) => {
  const { email, password } = req.body;

  // Validate credentials (simplified)
  if (password !== "correct") {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  // ❌ Store session in memory
  const sessionId = uuidv4();
  sessions[sessionId] = { userId: "user-1", email, createdAt: Date.now() };

  res.json({ sessionId });
});

app.get("/profile", (req, res) => {
  const sessionId = req.headers.authorization;

  // ❌ Look up session from memory
  const session = sessions[sessionId ?? ""];
  if (!session) {
    return res.status(401).json({ error: "Not authenticated" });
  }

  res.json({ email: session.email, userId: session.userId });
});

app.post("/api/data", (req, res) => {
  const clientIp = req.ip ?? "unknown";

  // ❌ Rate limiting in memory
  if (!rateLimits[clientIp]) {
    rateLimits[clientIp] = { count: 0, resetAt: Date.now() + 60000 };
  }
  rateLimits[clientIp].count++;

  if (rateLimits[clientIp].count > 100) {
    return res.status(429).json({ error: "Rate limit exceeded" });
  }

  res.json({ data: "your data" });
});
```

**✅ AFTER — Stateless Express App:**

```typescript
import express from "express";
import jwt from "jsonwebtoken";
import { createClient } from "redis";

const app = express();
app.use(express.json());

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

const JWT_SECRET = process.env.JWT_SECRET!;

// ✅ No in-memory state — all state lives externally

app.post("/login", (req, res) => {
  const { email, password } = req.body;

  if (password !== "correct") {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  // ✅ JWT: self-contained token — no server-side storage needed
  const token = jwt.sign({ userId: "user-1", email }, JWT_SECRET, {
    expiresIn: "24h",
  });

  res.json({ token });
});

app.get("/profile", (req, res) => {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Not authenticated" });
  }

  try {
    // ✅ Token is self-contained — any instance can verify it
    const payload = jwt.verify(authHeader.slice(7), JWT_SECRET) as {
      userId: string;
      email: string;
    };
    res.json({ email: payload.email, userId: payload.userId });
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
});

app.post("/api/data", async (req, res) => {
  const clientIp = req.ip ?? "unknown";
  const redisKey = `ratelimit:${clientIp}`;

  // ✅ Rate limiting in Redis — shared across all instances
  const current = await redis.incr(redisKey);
  if (current === 1) {
    await redis.expire(redisKey, 60); // Reset after 60 seconds
  }

  if (current > 100) {
    return res.status(429).json({ error: "Rate limit exceeded" });
  }

  res.json({ data: "your data" });
});
```

**Key difference:** Start 5 instances of the stateless version behind a load balancer — they all work perfectly because no request depends on which instance handled the previous request.

### The 12-Factor App: Process Principle

The [12-Factor App](https://12factor.net/processes) methodology (written by Heroku engineers) states:

> **Factor VI — Processes:** Execute the app as one or more stateless processes. Any data that needs to persist must be stored in a stateful backing service (database, Redis, S3).

This means:
- Your app processes are **disposable** — they can be started or stopped at any moment
- Memory and local filesystem are treated as a **single-request cache** only
- Never assume that anything stored in memory will be available for the next request
- Sticky sessions are a violation of 12-factor — if you need session data, store it in Redis

---

## Section 4: Hands-On Exercises

### Exercise 1: Build a Retry Utility

Create a generic `withRetry<T>()` function with full configuration.

**Requirements:**
1. Configurable: `maxAttempts`, `baseDelay`, `backoffMultiplier`, `jitter`, `maxDelay`
2. Accepts a `retryableErrors` predicate function
3. Returns the result of the first successful call
4. Throws a `RetryError` with attempt count and last error after exhausting retries

**Test cases to write:**

```typescript
import { describe, it, expect, vi } from "vitest";
import { withRetry, RetryError } from "./retry";

describe("withRetry", () => {
  it("returns result on first success", async () => {
    const fn = vi.fn().mockResolvedValue("success");
    const result = await withRetry(fn, { maxAttempts: 3 });
    expect(result).toBe("success");
    expect(fn).toHaveBeenCalledTimes(1);
  });

  it("retries on failure and succeeds on 4th attempt", async () => {
    const fn = vi
      .fn()
      .mockRejectedValueOnce(new Error("fail 1"))
      .mockRejectedValueOnce(new Error("fail 2"))
      .mockRejectedValueOnce(new Error("fail 3"))
      .mockResolvedValue("success on 4th");

    const result = await withRetry(fn, { maxAttempts: 5, baseDelay: 10 });
    expect(result).toBe("success on 4th");
    expect(fn).toHaveBeenCalledTimes(4);
  });

  it("throws RetryError after exhausting all attempts", async () => {
    const fn = vi.fn().mockRejectedValue(new Error("always fails"));

    await expect(
      withRetry(fn, { maxAttempts: 3, baseDelay: 10 })
    ).rejects.toThrow(RetryError);
    expect(fn).toHaveBeenCalledTimes(3);
  });

  it("does NOT retry on 400/401/403 errors", async () => {
    const clientError = new Error("Bad Request");
    (clientError as any).status = 400;

    const fn = vi.fn().mockRejectedValue(clientError);

    await expect(
      withRetry(fn, {
        maxAttempts: 5,
        baseDelay: 10,
        retryableErrors: (err) => (err as any).status >= 500,
      })
    ).rejects.toThrow("Bad Request");

    // Should only be called once — no retry
    expect(fn).toHaveBeenCalledTimes(1);
  });

  it("applies exponential backoff timing", async () => {
    const delays: number[] = [];
    const originalSetTimeout = globalThis.setTimeout;

    vi.useFakeTimers();

    const fn = vi
      .fn()
      .mockRejectedValueOnce(new Error("fail"))
      .mockRejectedValueOnce(new Error("fail"))
      .mockResolvedValue("success");

    const promise = withRetry(fn, {
      maxAttempts: 5,
      baseDelay: 1000,
      backoffMultiplier: 2,
      jitter: false, // Disable jitter for predictable testing
    });

    await vi.advanceTimersByTimeAsync(1000); // 1st retry: 1000ms
    await vi.advanceTimersByTimeAsync(2000); // 2nd retry: 2000ms

    const result = await promise;
    expect(result).toBe("success");

    vi.useRealTimers();
  });
});
```

### Exercise 2: Implement Idempotency Middleware

Build Express middleware that prevents duplicate processing.

**Requirements:**
1. Read `Idempotency-Key` header from POST requests
2. Store results in a `Map<string, StoredResponse>` (for simplicity)
3. If key already processed → return cached response without re-executing
4. If no key provided → proceed normally (no protection)

**Test scenario:**

```typescript
import express from "express";
import request from "supertest";
import { describe, it, expect, beforeEach } from "vitest";
import { idempotencyMiddleware } from "./idempotency";

describe("Idempotency Middleware", () => {
  let app: express.Express;
  let balance: number;

  beforeEach(() => {
    balance = 1000; // Reset balance
    app = express();
    app.use(express.json());
    app.use(idempotencyMiddleware());

    app.post("/api/payments", (req, res) => {
      const { amount } = req.body;
      balance -= amount; // Side effect: deduct balance
      res.status(201).json({ balance, deducted: amount });
    });

    app.get("/api/balance", (req, res) => {
      res.json({ balance });
    });
  });

  it("deducts only once when same idempotency key sent 5 times", async () => {
    const key = "payment-unique-key-123";

    // Send the same payment 5 times with same idempotency key
    for (let i = 0; i < 5; i++) {
      const res = await request(app)
        .post("/api/payments")
        .set("Idempotency-Key", key)
        .send({ amount: 100 });

      expect(res.status).toBe(201);
      expect(res.body.deducted).toBe(100);
    }

    // Balance should only be deducted ONCE (1000 - 100 = 900)
    const balanceRes = await request(app).get("/api/balance");
    expect(balanceRes.body.balance).toBe(900);
  });

  it("processes different keys independently", async () => {
    await request(app)
      .post("/api/payments")
      .set("Idempotency-Key", "key-1")
      .send({ amount: 100 });

    await request(app)
      .post("/api/payments")
      .set("Idempotency-Key", "key-2")
      .send({ amount: 200 });

    const balanceRes = await request(app).get("/api/balance");
    expect(balanceRes.body.balance).toBe(700); // 1000 - 100 - 200
  });

  it("processes request normally without idempotency key", async () => {
    // No Idempotency-Key header — each request processed independently
    await request(app).post("/api/payments").send({ amount: 50 });
    await request(app).post("/api/payments").send({ amount: 50 });

    const balanceRes = await request(app).get("/api/balance");
    expect(balanceRes.body.balance).toBe(900); // 1000 - 50 - 50 (both processed)
  });
});
```

### Exercise 3: Convert Stateful to Stateless

**Given:** A stateful Express app with in-memory sessions:

```typescript
// ❌ stateful-app.ts — breaks with multiple instances
const sessions: Record<string, { userId: string; email: string }> = {};

app.post("/login", (req, res) => {
  const sessionId = uuidv4();
  sessions[sessionId] = { userId: "user-1", email: req.body.email };
  res.json({ sessionId });
});

app.get("/me", (req, res) => {
  const session = sessions[req.headers.authorization ?? ""];
  if (!session) return res.status(401).json({ error: "Unauthorized" });
  res.json(session);
});
```

**Your task:**
1. Convert to JWT-based auth (self-contained, no server memory)
2. Start 2 instances on different ports (3001 and 3002)
3. Write a test script that alternates requests between the two ports
4. Verify BOTH instances can authenticate the same user (no sticky sessions needed)

**Verification script:**

```typescript
// test-stateless.ts
async function testStateless() {
  // Login on instance 1 (port 3001)
  const loginRes = await fetch("http://localhost:3001/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email: "test@example.com", password: "secret" }),
  });
  const { token } = await loginRes.json();
  console.log("Got token from instance 1");

  // Use token on instance 2 (port 3002) — should work!
  const profileRes = await fetch("http://localhost:3002/me", {
    headers: { Authorization: `Bearer ${token}` },
  });
  const profile = await profileRes.json();
  console.log("Profile from instance 2:", profile);

  // Alternate between instances 10 times
  for (let i = 0; i < 10; i++) {
    const port = i % 2 === 0 ? 3001 : 3002;
    const res = await fetch(`http://localhost:${port}/me`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    const data = await res.json();
    console.log(`Request ${i + 1} → port ${port} → ${data.email}`);
  }

  console.log("✅ All requests succeeded — stateless design confirmed!");
}

testStateless();
```

### Exercise 4: Combine All Three — Resilient Payment API

Build a production-style payment API that combines retries, idempotency, and stateless design.

**Architecture:**

```
Client (with retry + backoff)
  → Load Balancer (round-robin)
    → Instance 1 (stateless, JWT auth)
    → Instance 2 (stateless, JWT auth)
      → Idempotency check (Redis)
      → Process payment
      → Store result
```

**Requirements:**

1. **Stateless:** JWT auth, Redis for rate limits and idempotency storage
2. **Idempotent:** `Idempotency-Key` header on `POST /payments` prevents double charges
3. **Client retries:** Client uses `withRetry()` with exponential backoff

**Server implementation:**

```typescript
import express from "express";
import jwt from "jsonwebtoken";
import { createClient } from "redis";

const app = express();
app.use(express.json());

const redis = createClient({ url: process.env.REDIS_URL || "redis://localhost:6379" });
await redis.connect();

const JWT_SECRET = process.env.JWT_SECRET || "dev-secret";

// Simulated user balances (in production: database)
const balances: Record<string, number> = { "user-1": 5000, "user-2": 3000 };

// Auth middleware (stateless — JWT)
function authenticate(req: express.Request, res: express.Response, next: express.NextFunction) {
  const auth = req.headers.authorization;
  if (!auth?.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing token" });
  }
  try {
    const payload = jwt.verify(auth.slice(7), JWT_SECRET) as { userId: string };
    (req as any).userId = payload.userId;
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
}

// Rate limiting (stateless — Redis)
async function rateLimit(req: express.Request, res: express.Response, next: express.NextFunction) {
  const key = `rate:${(req as any).userId}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, 60);
  if (count > 10) {
    return res.status(429).json({ error: "Rate limit exceeded", retryAfter: 60 });
  }
  next();
}

// Login (issues JWT)
app.post("/login", (req, res) => {
  const { email, password } = req.body;
  if (password !== "secret") return res.status(401).json({ error: "Bad credentials" });
  const token = jwt.sign({ userId: "user-1", email }, JWT_SECRET, { expiresIn: "1h" });
  res.json({ token });
});

// Payment endpoint (idempotent + stateless)
app.post("/payments", authenticate, rateLimit, async (req, res) => {
  const { amount, recipientId, description } = req.body;
  const userId = (req as any).userId;
  const idempotencyKey = req.headers["idempotency-key"] as string;

  if (!idempotencyKey) {
    return res.status(400).json({ error: "Idempotency-Key header required for payments" });
  }

  // Check idempotency (Redis)
  const redisKey = `idem:${userId}:${idempotencyKey}`;
  const existing = await redis.get(redisKey);

  if (existing) {
    // Already processed — return cached response
    const cached = JSON.parse(existing);
    return res.status(cached.status).json(cached.body);
  }

  // Acquire lock (prevent race condition)
  const lockKey = `lock:${redisKey}`;
  const acquired = await redis.set(lockKey, "1", { NX: true, EX: 30 });
  if (!acquired) {
    return res.status(409).json({ error: "Request already in progress" });
  }

  try {
    // Process payment
    if (!balances[userId] || balances[userId] < amount) {
      const response = { status: 400, body: { error: "Insufficient funds" } };
      await redis.setEx(redisKey, 86400, JSON.stringify(response));
      return res.status(400).json(response.body);
    }

    balances[userId] -= amount;

    const result = {
      id: `pay_${Date.now()}`,
      amount,
      recipientId,
      description,
      status: "completed",
      balanceAfter: balances[userId],
    };

    // Cache the response (24 hour TTL)
    const response = { status: 201, body: result };
    await redis.setEx(redisKey, 86400, JSON.stringify(response));

    res.status(201).json(result);
  } finally {
    await redis.del(lockKey);
  }
});

// Health check
app.get("/health", (req, res) => res.json({ status: "ok" }));

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Payment API running on port ${PORT}`));
```

**Client with retries:**

```typescript
import { v4 as uuidv4 } from "uuid";

async function makePayment(token: string, amount: number, description: string) {
  const idempotencyKey = uuidv4(); // Same key for all retry attempts!

  const result = await withRetry(
    async () => {
      const response = await fetch("http://localhost:3000/payments", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Authorization: `Bearer ${token}`,
          "Idempotency-Key": idempotencyKey,
        },
        body: JSON.stringify({ amount, recipientId: "user-2", description }),
      });

      if (response.status >= 500) {
        throw new Error(`Server error: ${response.status}`);
      }
      if (response.status === 429) {
        throw new Error("Rate limited");
      }
      if (response.status >= 400) {
        const err = new Error(`Client error: ${response.status}`);
        (err as any).status = response.status;
        throw err;
      }

      return response.json();
    },
    {
      maxAttempts: 4,
      baseDelay: 1000,
      jitter: true,
      retryableErrors: (error) => {
        // Don't retry client errors (4xx)
        if ((error as any).status >= 400 && (error as any).status < 500) {
          return false;
        }
        return true;
      },
    }
  );

  return result;
}

// Usage
const token = "..."; // From login
const payment = await makePayment(token, 50, "Lunch");
console.log("Payment processed:", payment);
// Even if this was retried 3 times due to network issues,
// the customer was only charged once (idempotency key!)
```

**What this demonstrates:**
- **Stateless:** Any server instance can handle any request (JWT + Redis)
- **Idempotent:** Same idempotency key = same result, even across retries
- **Retries:** Client automatically retries on 5xx/network errors with backoff
- **Combined:** A real production payment flow pattern

---

## Summary

- **Retries with exponential backoff** protect against transient failures — but never retry client errors (4xx)
- **Jitter** prevents thundering herd by spreading retry attempts across time
- **Circuit breakers** stop calling a failing service entirely (when retries aren't enough)
- **Idempotency keys** let clients safely retry without causing duplicate side effects (critical for payments)
- **Stateless design** means each request is self-contained — enabling horizontal scaling, easy deploys, and serverless
- **External state stores** (Redis, S3, databases) replace in-memory state for anything that must persist
- **12-Factor App** principle: "Execute the app as one or more stateless processes"
- These three patterns work **together** in production: stateless services + idempotent endpoints + clients that retry safely

---

**Next:** [13.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
