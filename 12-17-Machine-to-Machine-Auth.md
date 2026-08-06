# 12.17 Machine-to-Machine Authentication

## What is M2M Authentication?

Machine-to-Machine (M2M) authentication is how services identify and trust each other **without a human logging in**. No username, no password prompt, no browser redirect — just one service proving its identity to another programmatically.

**Where M2M auth happens:**
- Microservice A calls Microservice B's API
- A cron job calls your production API
- CI/CD pipeline deploys to your infrastructure
- IoT device reports data to your server
- Your backend calls a third-party API (Stripe, AWS, Twilio)
- A webhook sender proves its identity (covered in [12.16](12-16-Webhooks))

> **Video:** [API Authentication Methods Explained](https://www.youtube.com/watch?v=GhrvZ5nUWNg) — ByteByteGo

---

## Overview of M2M Auth Mechanisms

| Method | Security Level | Complexity | Best For |
|--------|---------------|------------|----------|
| **API Keys** | Low-Medium | Very simple | Third-party API access, internal tools |
| **HMAC Signing** | High | Medium | Webhook verification, request integrity |
| **AWS Signature v4** | Very High | High | AWS services, SigV4-compatible APIs |
| **OAuth 2.0 Client Credentials** | High | Medium | Microservices, third-party integrations |
| **Mutual TLS (mTLS)** | Very High | High | Service mesh, banking, zero-trust |
| **JWT with RS256** | High | Medium | Distributed services, public key verification |

---

## API Keys

The simplest form of M2M auth. A long random string that identifies the caller.

### How They Work

```
Client                              Server
   │                                   │
   │  GET /api/data                    │
   │  Header: X-API-Key: sk_live_abc123│
   │  ──────────────────────────────►  │
   │                                   │  Look up key in database
   │                                   │  Check permissions/rate limit
   │  ◄──────────────────────────────  │
   │  200 OK { data: [...] }           │
```

### Implementation

**Server — validating API keys:**

```typescript
import express, { Request, Response, NextFunction } from "express";
import crypto from "crypto";
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();
const app = express();
app.use(express.json());

// Generate a secure API key
function generateApiKey(): string {
  const prefix = "sk_live_";
  const key = crypto.randomBytes(32).toString("base64url");
  return `${prefix}${key}`;
}

// Middleware: validate API key
async function validateApiKey(
  req: Request,
  res: Response,
  next: NextFunction
): Promise<void> {
  const apiKey = req.headers["x-api-key"] as string;

  if (!apiKey) {
    res.status(401).json({ error: "API key required" });
    return;
  }

  // Hash the key before looking it up (store hashes, not plaintext!)
  const keyHash = crypto.createHash("sha256").update(apiKey).digest("hex");

  const keyRecord = await prisma.apiKey.findUnique({
    where: { hash: keyHash },
    include: { owner: true },
  });

  if (!keyRecord || keyRecord.revokedAt) {
    res.status(401).json({ error: "Invalid API key" });
    return;
  }

  // Check rate limit
  if (keyRecord.requestCount >= keyRecord.rateLimit) {
    res.status(429).json({ error: "Rate limit exceeded" });
    return;
  }

  // Attach owner info to request
  (req as any).apiKeyOwner = keyRecord.owner;
  next();
}

// Protected route
app.get("/api/data", validateApiKey, (req: Request, res: Response) => {
  res.json({ data: "secret stuff", owner: (req as any).apiKeyOwner.name });
});

// Key management endpoint
app.post("/api/keys", async (req: Request, res: Response) => {
  const key = generateApiKey();
  const hash = crypto.createHash("sha256").update(key).digest("hex");

  await prisma.apiKey.create({
    data: {
      hash,
      prefix: key.slice(0, 12), // Store prefix for identification
      ownerId: req.body.ownerId,
      rateLimit: 1000,
    },
  });

  // Return the key ONCE — it can never be retrieved again
  res.status(201).json({
    key, // Show only at creation time
    message: "Store this key securely. It cannot be retrieved again.",
  });
});

app.listen(3000);
```

### API Key Best Practices

- **Store hashed** — never store plaintext API keys in your database
- **Prefix keys** — `sk_live_`, `sk_test_`, `pk_` (like Stripe does) for easy identification
- **Support rotation** — allow multiple active keys so clients can rotate without downtime
- **Rate limit per key** — prevent abuse from a single key
- **Set expiration** — keys should expire and be rotated periodically
- **Scope permissions** — keys can have different access levels (read-only, write, admin)

---

## HMAC Signing

HMAC (Hash-based Message Authentication Code) proves both **identity** (who sent it) and **integrity** (the message wasn't tampered with).

### What It Is

Both client and server share a secret. The client computes a hash of the request body using that secret and includes it in the request. The server recomputes the hash and compares.

```
HMAC = Hash(secret + message)
```

Unlike a plain hash, HMAC uses a secret key — so even if an attacker sees the message, they can't forge the signature without the secret.

### Node.js Implementation

**Client — signing a request:**

```typescript
import crypto from "crypto";

interface SignedRequest {
  url: string;
  method: string;
  headers: Record<string, string>;
  body: string;
}

function signRequest(
  url: string,
  method: string,
  body: object,
  secret: string
): SignedRequest {
  const timestamp = Math.floor(Date.now() / 1000).toString();
  const bodyStr = JSON.stringify(body);

  // Create the string to sign (include timestamp to prevent replay)
  const stringToSign = `${timestamp}.${bodyStr}`;

  // Compute HMAC-SHA256
  const signature = crypto
    .createHmac("sha256", secret)
    .update(stringToSign)
    .digest("hex");

  return {
    url,
    method,
    headers: {
      "Content-Type": "application/json",
      "X-Timestamp": timestamp,
      "X-Signature": `sha256=${signature}`,
    },
    body: bodyStr,
  };
}

// Usage
const secret = process.env.HMAC_SECRET!;
const signed = signRequest(
  "https://api.example.com/webhooks",
  "POST",
  { event: "order.created", orderId: "12345" },
  secret
);

const response = await fetch(signed.url, {
  method: signed.method,
  headers: signed.headers,
  body: signed.body,
});
```

**Server — verifying a request:**

```typescript
import express, { Request, Response, NextFunction } from "express";
import crypto from "crypto";

const HMAC_SECRET = process.env.HMAC_SECRET!;
const TIMESTAMP_TOLERANCE = 300; // 5 minutes

function verifyHmacSignature(
  req: Request,
  res: Response,
  next: NextFunction
): void {
  const signature = req.headers["x-signature"] as string;
  const timestamp = req.headers["x-timestamp"] as string;

  if (!signature || !timestamp) {
    res.status(401).json({ error: "Missing signature or timestamp" });
    return;
  }

  // 1. Check timestamp (prevent replay attacks)
  const now = Math.floor(Date.now() / 1000);
  const requestTime = parseInt(timestamp, 10);

  if (Math.abs(now - requestTime) > TIMESTAMP_TOLERANCE) {
    res.status(401).json({ error: "Request timestamp too old" });
    return;
  }

  // 2. Recompute the signature
  const body = JSON.stringify(req.body);
  const stringToSign = `${timestamp}.${body}`;

  const expectedSignature =
    "sha256=" +
    crypto.createHmac("sha256", HMAC_SECRET).update(stringToSign).digest("hex");

  // 3. Compare using timing-safe comparison (prevents timing attacks)
  const sigBuffer = Buffer.from(signature);
  const expectedBuffer = Buffer.from(expectedSignature);

  if (
    sigBuffer.length !== expectedBuffer.length ||
    !crypto.timingSafeEqual(sigBuffer, expectedBuffer)
  ) {
    res.status(401).json({ error: "Invalid signature" });
    return;
  }

  // Signature valid!
  next();
}

const app = express();
app.use(express.json());

app.post("/api/secure", verifyHmacSignature, (req: Request, res: Response) => {
  res.json({ message: "Authenticated!", data: req.body });
});

app.listen(3000, () => {
  console.log("HMAC-authenticated server running on port 3000");
});
```

### Real-World HMAC Usage

- **Stripe:** Signs webhooks with `HMAC-SHA256(webhook_secret, timestamp + "." + payload)`
- **GitHub:** Signs webhooks with `HMAC-SHA256(secret, payload)` → `X-Hub-Signature-256` header
- **AWS:** Uses HMAC-SHA256 as part of Signature v4 (more complex, see below)
- **Slack:** Signs requests with `HMAC-SHA256(signing_secret, "v0:" + timestamp + ":" + body)`

---

## AWS Signature v4 (SigV4)

Every single AWS API call is authenticated using Signature Version 4. When you call `aws s3 ls` or use the AWS SDK, SigV4 is happening behind the scenes.

### What It Is

SigV4 creates a signature from:
1. The HTTP request details (method, path, query string, headers)
2. The request body
3. Your AWS credentials (Access Key + Secret Key)
4. The current date, region, and service

This proves: who you are, that the request wasn't modified in transit, and when it was sent.

### How the Algorithm Works

```
Step 1: Create Canonical Request
   Method + Path + Query + Headers + Signed Headers + Body Hash

Step 2: Create String to Sign
   Algorithm + Date + Credential Scope + Hash(Canonical Request)

Step 3: Calculate Signature
   Derived Key = HMAC("AWS4" + secret, date, region, service, "aws4_request")
   Signature = HMAC(Derived Key, String to Sign)

Step 4: Add Authorization Header
   Authorization: AWS4-HMAC-SHA256 Credential=AKIA.../scope, SignedHeaders=..., Signature=...
```

### Using the AWS SDK (Automatic SigV4)

The SDK signs all requests automatically. You never compute SigV4 manually in normal usage:

```typescript
import { S3Client, ListBucketsCommand } from "@aws-sdk/client-s3";

// SDK handles SigV4 signing automatically
const s3 = new S3Client({
  region: "us-east-1",
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
  },
});

const result = await s3.send(new ListBucketsCommand({}));
console.log(result.Buckets);
```

### Signing Your Own Requests (API Gateway IAM Auth)

When you have an API Gateway endpoint with IAM authorization, you need to sign requests with SigV4:

```typescript
import { SignatureV4 } from "@smithy/signature-v4";
import { Sha256 } from "@aws-crypto/sha256-js";
import { HttpRequest } from "@smithy/protocol-http";

const signer = new SignatureV4({
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
  },
  region: "us-east-1",
  service: "execute-api",
  sha256: Sha256,
});

async function callApiGateway(
  path: string,
  body: object
): Promise<Response> {
  const url = new URL(`https://abc123.execute-api.us-east-1.amazonaws.com${path}`);

  const request = new HttpRequest({
    method: "POST",
    hostname: url.hostname,
    path: url.pathname,
    headers: {
      "Content-Type": "application/json",
      host: url.hostname,
    },
    body: JSON.stringify(body),
  });

  // Sign the request
  const signedRequest = await signer.sign(request);

  // Make the request with signed headers
  const response = await fetch(url.toString(), {
    method: "POST",
    headers: signedRequest.headers as Record<string, string>,
    body: JSON.stringify(body),
  });

  return response;
}

// Usage
const result = await callApiGateway("/prod/users", { name: "Alice" });
console.log(await result.json());
```

### When You'd Implement SigV4

- Calling API Gateway endpoints with IAM authorization
- Building custom APIs that accept SigV4-signed requests (AWS-compatible)
- Calling AWS services without the SDK (rare but possible)
- Building tools that interact with AWS APIs directly

---

## OAuth 2.0 Client Credentials Grant

The OAuth 2.0 Client Credentials grant is purpose-built for M2M auth. No user login — a service exchanges its credentials for an access token.

### The Flow

```
┌──────────────┐                              ┌─────────────────┐
│  Service A   │                              │  Auth Server    │
│  (client)    │                              │  (Cognito/Auth0)│
└──────┬───────┘                              └────────┬────────┘
       │                                               │
       │  POST /oauth/token                            │
       │  grant_type=client_credentials                │
       │  client_id=xxx                                │
       │  client_secret=yyy                            │
       │  scope=read:users                             │
       │  ─────────────────────────────────────────►   │
       │                                               │
       │  ◄─────────────────────────────────────────   │
       │  { access_token: "eyJ...", expires_in: 3600 } │
       │                                               │
       │                                               │
┌──────┴───────┐                              ┌────────┴────────┐
│  Service A   │                              │  Service B      │
│  (now has    │                              │  (API server)   │
│   token)     │                              │                 │
└──────┬───────┘                              └────────┬────────┘
       │                                               │
       │  GET /api/users                               │
       │  Authorization: Bearer eyJ...                 │
       │  ─────────────────────────────────────────►   │
       │                                               │  Verify token
       │  ◄─────────────────────────────────────────   │
       │  200 OK { users: [...] }                      │
```

### Implementation with Auth0

**Step 1: Register a Machine-to-Machine Application in Auth0:**
1. Auth0 Dashboard → Applications → Create Application
2. Choose "Machine to Machine Applications"
3. Select the API it should access
4. Grant the necessary scopes
5. Copy `client_id` and `client_secret`

**Step 2: Request a token (Service A — the caller):**

```typescript
interface TokenResponse {
  access_token: string;
  token_type: string;
  expires_in: number;
  scope: string;
}

class M2MClient {
  private token: string | null = null;
  private tokenExpiry: number = 0;

  constructor(
    private clientId: string,
    private clientSecret: string,
    private tokenUrl: string,
    private audience: string
  ) {}

  async getToken(): Promise<string> {
    // Return cached token if still valid
    if (this.token && Date.now() < this.tokenExpiry) {
      return this.token;
    }

    // Request a new token
    const response = await fetch(this.tokenUrl, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        grant_type: "client_credentials",
        client_id: this.clientId,
        client_secret: this.clientSecret,
        audience: this.audience,
      }),
    });

    if (!response.ok) {
      throw new Error(`Token request failed: ${response.status}`);
    }

    const data: TokenResponse = await response.json();

    // Cache the token (expire 60s early to be safe)
    this.token = data.access_token;
    this.tokenExpiry = Date.now() + (data.expires_in - 60) * 1000;

    return this.token;
  }

  async callApi(url: string, options: RequestInit = {}): Promise<Response> {
    const token = await this.getToken();

    return fetch(url, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${token}`,
        "Content-Type": "application/json",
      },
    });
  }
}

// Usage
const client = new M2MClient(
  process.env.AUTH0_CLIENT_ID!,
  process.env.AUTH0_CLIENT_SECRET!,
  "https://your-tenant.auth0.com/oauth/token",
  "https://api.example.com"
);

const response = await client.callApi("https://api.example.com/users");
const users = await response.json();
```

**Step 3: Verify the token (Service B — the API):**

```typescript
import express, { Request, Response, NextFunction } from "express";
import jwt from "jsonwebtoken";
import jwksClient from "jwks-rsa";

const ISSUER = "https://your-tenant.auth0.com/";
const AUDIENCE = "https://api.example.com";

// JWKS client to fetch Auth0's public keys
const jwks = jwksClient({
  jwksUri: `${ISSUER}.well-known/jwks.json`,
  cache: true,
  rateLimit: true,
});

function getSigningKey(kid: string): Promise<string> {
  return new Promise((resolve, reject) => {
    jwks.getSigningKey(kid, (err, key) => {
      if (err) return reject(err);
      resolve(key!.getPublicKey());
    });
  });
}

async function verifyM2MToken(
  req: Request,
  res: Response,
  next: NextFunction
): Promise<void> {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith("Bearer ")) {
    res.status(401).json({ error: "Bearer token required" });
    return;
  }

  const token = authHeader.split(" ")[1];

  try {
    // Decode header to get key ID
    const decoded = jwt.decode(token, { complete: true });
    if (!decoded) throw new Error("Invalid token");

    const kid = decoded.header.kid!;
    const publicKey = await getSigningKey(kid);

    // Verify token signature, issuer, audience
    const payload = jwt.verify(token, publicKey, {
      algorithms: ["RS256"],
      issuer: ISSUER,
      audience: AUDIENCE,
    });

    (req as any).auth = payload;
    next();
  } catch (err) {
    res.status(401).json({ error: "Invalid token" });
  }
}

const app = express();
app.use(express.json());

app.get("/api/users", verifyM2MToken, (req: Request, res: Response) => {
  const scopes = ((req as any).auth.scope || "").split(" ");

  if (!scopes.includes("read:users")) {
    res.status(403).json({ error: "Insufficient scope" });
    return;
  }

  res.json({ users: [{ id: 1, name: "Alice" }] });
});

app.listen(3000);
```

### When to Use Client Credentials

- Microservices calling each other within your infrastructure
- Backend calling third-party APIs (where you register as an OAuth client)
- Scheduled jobs (cron) that need API access
- Any service-to-service communication that needs proper token management

---

## Mutual TLS (mTLS)

In normal TLS, only the server proves its identity (client verifies server's certificate). In **mutual TLS**, both sides present certificates — the server also verifies the client.

### Where It's Used

- Service mesh (Istio, Linkerd — all service-to-service traffic is mTLS)
- Banking and financial APIs
- IoT device authentication
- Zero-trust networks
- Payment processing (PCI DSS compliance)

### Brief Node.js Example

```typescript
import https from "https";
import fs from "fs";

// Server — requires client certificate
const server = https.createServer(
  {
    cert: fs.readFileSync("./certs/server-cert.pem"),
    key: fs.readFileSync("./certs/server-key.pem"),
    ca: fs.readFileSync("./certs/ca-cert.pem"), // CA that signed client certs
    requestCert: true, // Request client certificate
    rejectUnauthorized: true, // Reject if client cert is invalid
  },
  (req, res) => {
    const clientCert = (req.socket as any).getPeerCertificate();
    console.log(`Authenticated client: ${clientCert.subject.CN}`);
    res.writeHead(200);
    res.end(JSON.stringify({ message: "Authenticated via mTLS" }));
  }
);

server.listen(8443, () => {
  console.log("mTLS server running on port 8443");
});
```

```typescript
// Client — presents its certificate
const options = {
  hostname: "localhost",
  port: 8443,
  path: "/api/data",
  method: "GET",
  cert: fs.readFileSync("./certs/client-cert.pem"),
  key: fs.readFileSync("./certs/client-key.pem"),
  ca: fs.readFileSync("./certs/ca-cert.pem"),
};

const req = https.request(options, (res) => {
  let data = "";
  res.on("data", (chunk) => (data += chunk));
  res.on("end", () => console.log(JSON.parse(data)));
});

req.end();
```

> **Note:** In practice, mTLS is usually handled by infrastructure (service mesh, API gateway) rather than application code. You'd configure Istio or AWS API Gateway to require client certificates, not write the TLS logic yourself.

---

## JWT with Asymmetric Keys (RS256)

Instead of a shared secret (HS256), use a public/private key pair. The signing service holds the private key; verifying services only need the public key.

### How It Works

```
Service A (has private key)          Service B (has public key only)
         │                                      │
         │  1. Create JWT payload               │
         │  2. Sign with PRIVATE key (RS256)    │
         │  3. Send JWT in request              │
         │  ─────────────────────────────────►  │
         │                                      │  4. Verify signature
         │                                      │     with PUBLIC key
         │                                      │  5. If valid → trust claims
         │  ◄─────────────────────────────────  │
         │         200 OK                       │
```

**Advantage over shared secrets:** You can distribute the public key freely. If Service B is compromised, the attacker can verify tokens but can't forge new ones (needs the private key).

### Implementation

**Generate keys:**

```bash
# Generate RSA private key
openssl genrsa -out private.pem 2048

# Extract public key
openssl rsa -in private.pem -pubout -out public.pem
```

**Service A — sign tokens:**

```typescript
import jwt from "jsonwebtoken";
import fs from "fs";

const privateKey = fs.readFileSync("./keys/private.pem", "utf8");

function createServiceToken(serviceId: string, scopes: string[]): string {
  return jwt.sign(
    {
      sub: serviceId,
      scopes,
      iat: Math.floor(Date.now() / 1000),
    },
    privateKey,
    {
      algorithm: "RS256",
      expiresIn: "1h",
      issuer: "auth-service",
      audience: "api-service",
    }
  );
}

// Usage: Service A creates a token to call Service B
const token = createServiceToken("order-service", ["read:users", "write:orders"]);
console.log(token);
```

**Service B — verify tokens:**

```typescript
import jwt from "jsonwebtoken";
import fs from "fs";

const publicKey = fs.readFileSync("./keys/public.pem", "utf8");

function verifyServiceToken(token: string): jwt.JwtPayload {
  return jwt.verify(token, publicKey, {
    algorithms: ["RS256"],
    issuer: "auth-service",
    audience: "api-service",
  }) as jwt.JwtPayload;
}

// In Express middleware
function requireServiceAuth(req: Request, res: Response, next: NextFunction): void {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith("Bearer ")) {
    res.status(401).json({ error: "Bearer token required" });
    return;
  }

  try {
    const token = authHeader.split(" ")[1];
    const payload = verifyServiceToken(token);
    (req as any).service = payload;
    next();
  } catch (err) {
    res.status(401).json({ error: "Invalid service token" });
  }
}
```

---

## Comparison: When to Use Which

| Method | Security | Complexity | Use Case |
|--------|----------|------------|----------|
| **API Keys** | ⭐⭐ | ⭐ (simplest) | Third-party API access, internal tools, dev environments |
| **HMAC** | ⭐⭐⭐⭐ | ⭐⭐ | Webhook verification, request signing, short-lived requests |
| **SigV4** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | AWS services, API Gateway IAM auth |
| **Client Credentials** | ⭐⭐⭐⭐ | ⭐⭐⭐ | Microservices (with proper auth server), third-party OAuth |
| **mTLS** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Service mesh, banking, zero-trust, IoT |
| **JWT RS256** | ⭐⭐⭐⭐ | ⭐⭐⭐ | Distributed services, no shared secret needed |

### Decision Guide

```
Need simplest solution for internal tool?
  → API Keys

Need to verify webhook authenticity?
  → HMAC (matches what Stripe/GitHub use)

Calling AWS services or API Gateway with IAM?
  → SigV4 (SDK handles it)

Microservices calling each other, need token management?
  → OAuth 2.0 Client Credentials

Maximum security, both sides verify identity?
  → mTLS (usually infrastructure-level)

Distributed services, don't want shared secrets?
  → JWT with RS256 (public key verification)
```

---

## Practice Exercises

1. **HMAC signing client + server:** Build a client that signs requests with HMAC-SHA256 (including timestamp) and a server that verifies the signature. Reject requests older than 5 minutes. Test with valid and invalid signatures.

```typescript
// Exercise structure:
// client.ts — signs and sends a request
// server.ts — validates signature and timestamp, returns data or 401
```

2. **HMAC-protected API:** Create a full Express API where every endpoint requires HMAC signature verification. Create a middleware that extracts and verifies the signature. Build a client SDK that auto-signs all requests.

3. **OAuth 2.0 Client Credentials:** Sign up for Auth0 free tier. Create a Machine-to-Machine application. Build a client that requests a token and a server that verifies it using JWKS. Cache the token until it expires.

4. **SigV4 with API Gateway:** Create an API Gateway endpoint with IAM authorization. Use `@smithy/signature-v4` to sign requests from a Node.js client. Verify the request is rejected without proper signing.

---

## Summary

| Method | Key Concept | Implementation |
|--------|------------|----------------|
| **API Keys** | Long random string in header | Hash before storing, prefix for identification |
| **HMAC** | `HMAC(secret, timestamp + body)` | `crypto.createHmac("sha256", secret)` |
| **SigV4** | AWS's standard request signing | AWS SDK does it automatically; `@smithy/signature-v4` for manual |
| **Client Credentials** | Exchange `client_id` + `secret` for token | OAuth 2.0 token endpoint → Bearer token in requests |
| **mTLS** | Both sides present certificates | `requestCert: true` in Node.js HTTPS, or use service mesh |
| **JWT RS256** | Private key signs, public key verifies | `jwt.sign(payload, privateKey, {algorithm: "RS256"})` |

- Start with **API Keys** for simple internal tools
- Use **HMAC** for webhook-style verification and request integrity
- Use **Client Credentials** for proper microservice auth with token management
- Let infrastructure handle **mTLS** (Istio, API Gateway) — don't implement in app code unless required
- **SigV4** is AWS-specific but good to understand since every AWS call uses it

---

**Next:** [13.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
