# 12.16 Webhooks

## What are Webhooks?

Webhooks are HTTP callbacks — when something happens in Service A, it sends an HTTP POST request to your server automatically. Instead of your app constantly asking "did anything happen yet?" (polling), the service tells you when something happens (push).

**Push vs Pull:**
- **Polling (pull):** Your app asks every 5 seconds: "Any new payments?" → Wasteful, slow
- **Webhook (push):** Stripe immediately POSTs to your endpoint: "Payment completed!" → Efficient, real-time

```
┌─────────────┐         HTTP POST          ┌──────────────────┐
│   Service   │  ─────────────────────────► │  Your Endpoint   │
│  (GitHub,   │   { event: "push", ... }    │  /webhooks/github │
│   Stripe)   │  ◄─────────────────────────  │                  │
└─────────────┘       200 OK (fast!)        └──────────────────┘
                                                     │
                                                     ▼
                                            Process event async
                                            (send email, update DB, etc.)
```

> **Video:** [Webhooks Explained](https://www.youtube.com/watch?v=41NOoEz3Tzc) — Fireship

> **Video:** [Webhook Security](https://www.youtube.com/watch?v=oBGfnAnWnXs) — Stripe Engineering

---

## Real-World Webhook Examples

| Service | Events | Use Case |
|---------|--------|----------|
| **GitHub** | push, pull_request, issues, release | CI/CD triggers, Slack notifications |
| **Stripe** | payment_intent.succeeded, invoice.paid, subscription.canceled | Update subscription status, send receipts |
| **Twilio** | SMS received, call completed | Auto-reply to messages, log calls |
| **SendGrid** | email delivered, bounced, opened | Track email engagement |
| **Slack** | message posted, channel created | Bot responses, workflow triggers |
| **Shopify** | order created, product updated | Inventory sync, fulfillment |

---

## Building a Webhook Receiver in Express

### Basic Structure

```typescript
import express from "express";

const app = express();

// IMPORTANT: Use raw body for signature verification
// Must be BEFORE express.json() for webhook routes
app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  (req, res) => {
    // 1. Respond immediately with 200 (services have short timeouts)
    res.status(200).json({ received: true });

    // 2. Process the event asynchronously
    const event = JSON.parse(req.body.toString());
    processEvent(event); // Don't await — respond fast!
  }
);

// Regular JSON parsing for other routes
app.use(express.json());

app.listen(3000, () => {
  console.log("Webhook receiver running on port 3000");
});
```

### Key Principles

1. **Respond fast (200 immediately)** — Services will retry if they don't get a 200 within a few seconds. Process the event after responding.

2. **Idempotency (handle duplicates)** — Services may send the same event multiple times (network issues, retries). Always check if you've already processed an event.

3. **Verify signatures** — Never trust the payload without verifying it came from the expected sender.

```typescript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

async function processEvent(event: WebhookEvent): Promise<void> {
  // Check if already processed (idempotency)
  const existing = await prisma.processedEvent.findUnique({
    where: { eventId: event.id },
  });

  if (existing) {
    console.log(`Event ${event.id} already processed, skipping`);
    return;
  }

  // Process the event
  switch (event.type) {
    case "payment_intent.succeeded":
      await handlePaymentSuccess(event.data);
      break;
    case "customer.subscription.deleted":
      await handleSubscriptionCanceled(event.data);
      break;
    default:
      console.log(`Unhandled event type: ${event.type}`);
  }

  // Mark as processed
  await prisma.processedEvent.create({
    data: {
      eventId: event.id,
      type: event.type,
      processedAt: new Date(),
    },
  });
}
```

---

## Securing Webhooks

Never blindly trust incoming webhook requests. Anyone could POST to your endpoint and fake an event.

### Signature Verification (HMAC-SHA256)

The standard pattern: the service signs the payload with a shared secret, includes the signature in a header. You recompute the signature and compare.

```
Service                             Your Server
   │                                     │
   │  1. Compute HMAC-SHA256(secret, body)
   │  2. Include signature in header     │
   │  ──────────────────────────────────►│
   │     Header: X-Signature: sha256=abc │
   │     Body: {"event": "..."}          │
   │                                     │
   │                      3. Recompute HMAC-SHA256(secret, body)
   │                      4. Compare with header signature
   │                      5. If match → process; if not → reject
   │  ◄──────────────────────────────────│
   │         200 OK (or 401 Unauthorized)│
```

### Timestamp Validation (Prevent Replay Attacks)

An attacker could intercept a valid signed webhook and replay it later. Timestamp validation prevents this:

```typescript
import crypto from "crypto";

function verifyTimestamp(
  timestampHeader: string,
  toleranceSeconds = 300 // 5 minutes
): boolean {
  const timestamp = parseInt(timestampHeader, 10);
  const now = Math.floor(Date.now() / 1000);
  const diff = Math.abs(now - timestamp);

  if (diff > toleranceSeconds) {
    console.error(`Webhook timestamp too old: ${diff}s difference`);
    return false;
  }

  return true;
}
```

### IP Allowlisting

Some services publish their webhook IP ranges. You can restrict requests to only those IPs:

```typescript
const ALLOWED_IPS = [
  "192.30.252.0/22", // GitHub
  "185.199.108.0/22", // GitHub
];

function isAllowedIP(ip: string): boolean {
  // In production, use a library like 'ip-range-check'
  return ALLOWED_IPS.some((range) => ipInRange(ip, range));
}
```

### Secret Rotation

Secrets should be rotated periodically. During rotation, accept signatures from both old and new secrets:

```typescript
function verifyWithRotation(
  payload: string,
  signature: string,
  secrets: string[]
): boolean {
  for (const secret of secrets) {
    const expected = crypto
      .createHmac("sha256", secret)
      .update(payload)
      .digest("hex");

    if (crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected))) {
      return true;
    }
  }
  return false;
}
```

---

## Complete Stripe Webhook Example

Stripe signs webhooks using their own library. Here's the full implementation:

```typescript
import express, { Request, Response } from "express";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const endpointSecret = process.env.STRIPE_WEBHOOK_SECRET!;

const app = express();

// Stripe needs the raw body for signature verification
app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  (req: Request, res: Response) => {
    const sig = req.headers["stripe-signature"] as string;

    let event: Stripe.Event;

    try {
      // Verify the signature using Stripe's library
      event = stripe.webhooks.constructEvent(req.body, sig, endpointSecret);
    } catch (err) {
      const message = err instanceof Error ? err.message : "Unknown error";
      console.error(`Webhook signature verification failed: ${message}`);
      res.status(400).send(`Webhook Error: ${message}`);
      return;
    }

    // Respond immediately
    res.status(200).json({ received: true });

    // Process the event
    switch (event.type) {
      case "payment_intent.succeeded": {
        const paymentIntent = event.data.object as Stripe.PaymentIntent;
        console.log(`Payment succeeded: ${paymentIntent.id}`);
        console.log(`Amount: ${paymentIntent.amount / 100} ${paymentIntent.currency}`);
        // Update order status in your database
        break;
      }

      case "customer.subscription.created": {
        const subscription = event.data.object as Stripe.Subscription;
        console.log(`New subscription: ${subscription.id}`);
        // Activate user's premium features
        break;
      }

      case "customer.subscription.deleted": {
        const subscription = event.data.object as Stripe.Subscription;
        console.log(`Subscription canceled: ${subscription.id}`);
        // Revoke premium features
        break;
      }

      case "invoice.payment_failed": {
        const invoice = event.data.object as Stripe.Invoice;
        console.log(`Payment failed for invoice: ${invoice.id}`);
        // Notify user, maybe send dunning email
        break;
      }

      default:
        console.log(`Unhandled event type: ${event.type}`);
    }
  }
);

app.listen(3000, () => {
  console.log("Stripe webhook receiver running on port 3000");
});
```

**Setup in Stripe Dashboard:**
1. Go to Developers → Webhooks
2. Add endpoint: `https://yourdomain.com/webhooks/stripe`
3. Select events to listen to
4. Copy the signing secret → set as `STRIPE_WEBHOOK_SECRET`

---

## Complete GitHub Webhook Example

GitHub uses HMAC-SHA256 with a shared secret:

```typescript
import express, { Request, Response } from "express";
import crypto from "crypto";

const GITHUB_WEBHOOK_SECRET = process.env.GITHUB_WEBHOOK_SECRET!;

const app = express();
app.use(express.json());

function verifyGitHubSignature(req: Request): boolean {
  const signature = req.headers["x-hub-signature-256"] as string;
  if (!signature) return false;

  const body = JSON.stringify(req.body);
  const expectedSignature =
    "sha256=" +
    crypto
      .createHmac("sha256", GITHUB_WEBHOOK_SECRET)
      .update(body)
      .digest("hex");

  // Use timingSafeEqual to prevent timing attacks
  try {
    return crypto.timingSafeEqual(
      Buffer.from(signature),
      Buffer.from(expectedSignature)
    );
  } catch {
    return false;
  }
}

app.post("/webhooks/github", (req: Request, res: Response) => {
  // Verify signature
  if (!verifyGitHubSignature(req)) {
    console.error("GitHub webhook signature verification failed");
    res.status(401).json({ error: "Invalid signature" });
    return;
  }

  // Respond immediately
  res.status(200).json({ received: true });

  // Process the event
  const event = req.headers["x-github-event"] as string;
  const payload = req.body;

  switch (event) {
    case "push": {
      const branch = payload.ref.replace("refs/heads/", "");
      const commits = payload.commits.length;
      const pusher = payload.pusher.name;
      console.log(`${pusher} pushed ${commits} commit(s) to ${branch}`);

      if (branch === "main") {
        // Trigger deployment
        triggerDeploy(payload);
      }
      break;
    }

    case "pull_request": {
      const action = payload.action; // opened, closed, merged, etc.
      const pr = payload.pull_request;
      console.log(`PR #${pr.number} ${action}: ${pr.title}`);

      if (action === "opened") {
        // Post a welcome comment, run checks, etc.
      }
      break;
    }

    case "issues": {
      const action = payload.action;
      const issue = payload.issue;
      console.log(`Issue #${issue.number} ${action}: ${issue.title}`);
      break;
    }

    default:
      console.log(`Unhandled GitHub event: ${event}`);
  }
});

async function triggerDeploy(payload: any): Promise<void> {
  console.log(`Deploying commit: ${payload.head_commit.id.slice(0, 7)}`);
  // Trigger your deployment pipeline here
}

app.listen(3000, () => {
  console.log("GitHub webhook receiver running on port 3000");
});
```

**Setup in GitHub:**
1. Go to your repo → Settings → Webhooks → Add webhook
2. Payload URL: `https://yourdomain.com/webhooks/github`
3. Content type: `application/json`
4. Secret: your `GITHUB_WEBHOOK_SECRET`
5. Events: choose which events to receive

---

## Testing Webhooks Locally

Your local machine isn't accessible from the internet. These tools create a public URL that tunnels to localhost:

### ngrok

```bash
# Install
brew install ngrok  # or download from ngrok.com

# Create a tunnel to localhost:3000
ngrok http 3000

# Output:
# Forwarding  https://abc123.ngrok-free.app → http://localhost:3000
```

Now use `https://abc123.ngrok-free.app/webhooks/github` as your webhook URL in GitHub.

### localtunnel

```bash
npx localtunnel --port 3000
# Output: your url is: https://fast-dog-42.loca.lt
```

### smee.io (GitHub's tool)

```bash
# Create a channel at https://smee.io
npx smee-client --url https://smee.io/your-channel --target http://localhost:3000/webhooks/github
```

Smee is nice because it stores events — you can replay them during development.

### Stripe CLI (for Stripe specifically)

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward events to your local server
stripe listen --forward-to localhost:3000/webhooks/stripe

# In another terminal, trigger test events
stripe trigger payment_intent.succeeded
```

---

## Webhook Reliability

### Retry Logic (Service Side)

Most services retry failed webhooks with exponential backoff:

| Attempt | Delay |
|---------|-------|
| 1st retry | 1 minute |
| 2nd retry | 5 minutes |
| 3rd retry | 30 minutes |
| 4th retry | 2 hours |
| 5th retry | 8 hours |
| Give up | After ~3 days |

**Your job:** Return 200 quickly, even if processing fails. Handle failures in your own retry/queue system.

### Dead Letter Queue Pattern

When processing fails, store the event for later retry:

```typescript
import { Queue } from "bullmq";
import { Redis } from "ioredis";

const redis = new Redis();
const webhookQueue = new Queue("webhooks", { connection: redis });

app.post("/webhooks/stripe", express.raw({ type: "application/json" }), async (req, res) => {
  // Verify signature (as before)...

  // Respond immediately
  res.status(200).json({ received: true });

  // Add to queue for reliable processing
  await webhookQueue.add("process-stripe-event", {
    event: JSON.parse(req.body.toString()),
    receivedAt: new Date().toISOString(),
  }, {
    attempts: 5,
    backoff: {
      type: "exponential",
      delay: 1000,
    },
  });
});
```

### Event Ordering

Webhooks may arrive out of order. Don't assume `invoice.created` arrives before `invoice.paid`. Design your handlers to be order-independent, or use timestamps/sequence numbers to sort.

```typescript
async function handleSubscriptionUpdate(event: any): Promise<void> {
  const subscription = event.data.object;

  // Use the event timestamp to avoid processing older events
  await prisma.subscription.updateMany({
    where: {
      stripeId: subscription.id,
      // Only update if this event is newer
      lastEventAt: { lt: new Date(event.created * 1000) },
    },
    data: {
      status: subscription.status,
      lastEventAt: new Date(event.created * 1000),
    },
  });
}
```

---

## Practice Exercises

1. **GitHub push webhook:** Create an Express endpoint that receives GitHub webhook for push events. Verify the `x-hub-signature-256` header using HMAC-SHA256. Log the pusher name, branch, and commit messages.

2. **ngrok integration:** Use ngrok to expose your local Express app to the internet. Configure a GitHub repo to send push events to your ngrok URL. Push a commit and watch your server process it.

3. **Stripe webhook receiver:** Build a Stripe webhook receiver that verifies the signature using the Stripe SDK and logs payment events. Use `stripe listen --forward-to localhost:3000/webhooks/stripe` for local testing.

4. **Replay attack protection:** Add timestamp validation to your GitHub webhook handler — reject any webhook where the delivery timestamp is more than 5 minutes old. Test by manually sending an old payload.

---

## Summary

- Webhooks are HTTP POST callbacks — services push events to your endpoint instead of you polling
- **Respond immediately** (200) and process async — services have short timeouts
- **Verify signatures** — HMAC-SHA256 is the standard pattern (Stripe, GitHub both use it)
- **Handle idempotently** — services may send duplicates; check event IDs before processing
- **Prevent replay attacks** — validate timestamps within an acceptable window
- Use **ngrok** or **Stripe CLI** for local development and testing
- For reliability: use queues (BullMQ), handle out-of-order events, implement dead letter queues
- Real-world services: GitHub (CI/CD triggers), Stripe (payment events), Twilio (messaging)

---

**Next:** [12.17 Machine-to-Machine Authentication →](12-17-Machine-to-Machine-Auth)
