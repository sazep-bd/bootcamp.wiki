# 15.8 Event-Driven Architecture

## What is Event-Driven?

Instead of services calling each other directly (coupled), they publish events. Other services react to events independently (decoupled).

```
Coupled:    OrderService → calls → EmailService → calls → InventoryService
Decoupled:  OrderService → publishes "OrderCreated" → EventBridge
              ├─ EmailService listens → sends confirmation
              ├─ InventoryService listens → decrements stock
              └─ AnalyticsService listens → records metric
```

> **Video:** [Event-Driven Architecture on AWS](https://www.youtube.com/watch?v=STKCRSUsyP0) — AWS re:Invent

> **Video:** [SQS vs SNS vs EventBridge](https://www.youtube.com/watch?v=RoKAEzdcr7k) — Be A Better Dev

---

## When to Use What

| Service | Use Case | Pattern |
|---------|----------|---------|
| **EventBridge** | Event routing (many producers → many consumers) | Event bus |
| **SQS** | Work queues (process jobs reliably, one consumer) | Queue |
| **SNS** | Fan-out notifications (one event → many subscribers) | Pub/Sub |

---

## EventBridge

Route events based on rules:

```typescript
import * as events from "aws-cdk-lib/aws-events";
import * as targets from "aws-cdk-lib/aws-events-targets";

// Custom event bus
const bus = new events.EventBus(this, "AppBus", { eventBusName: "myapp-events" });

// Rule: when OrderCreated → trigger Lambda
new events.Rule(this, "OrderCreatedRule", {
  eventBus: bus,
  eventPattern: {
    source: ["myapp.orders"],
    detailType: ["OrderCreated"],
  },
  targets: [
    new targets.LambdaFunction(sendEmailFn),
    new targets.LambdaFunction(updateInventoryFn),
  ],
});
```

**Publishing an event (from Lambda):**

```typescript
import { EventBridgeClient, PutEventsCommand } from "@aws-sdk/client-eventbridge";

const eb = new EventBridgeClient({});

await eb.send(new PutEventsCommand({
  Entries: [{
    Source: "myapp.orders",
    DetailType: "OrderCreated",
    EventBusName: "myapp-events",
    Detail: JSON.stringify({ orderId: "123", userId: "user-1", total: 4999 }),
  }],
}));
```

---

## SQS (Simple Queue Service)

Reliable message queue — messages are processed exactly once:

```typescript
import * as sqs from "aws-cdk-lib/aws-sqs";
import * as lambdaEventSources from "aws-cdk-lib/aws-lambda-event-sources";

const queue = new sqs.Queue(this, "OrderQueue", {
  visibilityTimeout: cdk.Duration.seconds(60),
  deadLetterQueue: {
    queue: new sqs.Queue(this, "DLQ"), // Failed messages go here
    maxReceiveCount: 3,
  },
});

// Lambda processes messages from the queue
processorFn.addEventSource(new lambdaEventSources.SqsEventSource(queue, {
  batchSize: 10,
}));
```

---

## SNS (Simple Notification Service)

Fan-out: one message → many subscribers:

```typescript
import * as sns from "aws-cdk-lib/aws-sns";
import * as subscriptions from "aws-cdk-lib/aws-sns-subscriptions";

const topic = new sns.Topic(this, "OrderTopic");

// Multiple subscribers
topic.addSubscription(new subscriptions.LambdaSubscription(emailFn));
topic.addSubscription(new subscriptions.SqsSubscription(analyticsQueue));
topic.addSubscription(new subscriptions.EmailSubscription("admin@myapp.com"));
```

---

## Common Patterns

### 1. API → Queue → Processor (async processing)
```
API Gateway → Lambda (fast response) → SQS → Processor Lambda (heavy work)
```

### 2. Event Bus → Fan-out (decoupled services)
```
OrderService → EventBridge → Email Lambda
                           → Inventory Lambda
                           → Analytics Lambda
```

### 3. DLQ (Dead Letter Queue) for failures
```
Queue → Lambda (fails 3 times) → DLQ (inspect manually later)
```

---

## Summary

- Event-driven decouples services (add consumers without changing producers)
- EventBridge for routing events by rules
- SQS for reliable work queues (one consumer)
- SNS for fan-out (one event, many consumers)
- DLQs catch failed messages for retry/inspection
- CDK defines all messaging infrastructure declaratively

---

**Next:** [16.9 Step Functions →](15-09-Step-Functions)
