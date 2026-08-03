# 16.13 Project: Serverless Application

## Overview

Build a complete event-driven serverless application using everything from Section 16. This is your AWS portfolio project.

**What you'll build:** An order processing system with:
- REST API (API Gateway + Lambda)
- DynamoDB for storage
- EventBridge for event routing
- Step Functions for order workflow
- S3 for file uploads (receipts)
- CloudWatch alarms and X-Ray tracing
- All defined in CDK (TypeScript)

---

## Architecture

```
Client → API Gateway → Lambda (create order)
                            ↓
                       DynamoDB (save order)
                            ↓
                       EventBridge ("OrderCreated")
                            ├─→ Step Function (process order workflow)
                            │     ├─ Validate → Charge → Ship → Notify
                            │     └─ On failure → DLQ
                            ├─→ Lambda (generate receipt PDF → S3)
                            └─→ Lambda (update analytics)
                            
CloudWatch ← All services emit logs/metrics
X-Ray ← Traces across all services
```

---

## Project Structure

```
serverless-orders/
├── infra/
│   ├── bin/app.ts
│   ├── lib/
│   │   ├── stacks/
│   │   │   ├── api-stack.ts
│   │   │   ├── data-stack.ts
│   │   │   ├── events-stack.ts
│   │   │   └── monitoring-stack.ts
│   │   └── constructs/
│   │       └── api-lambda.ts
│   ├── test/
│   │   └── stacks.test.ts
│   ├── cdk.json
│   └── package.json
├── src/
│   ├── handlers/
│   │   ├── create-order.ts
│   │   ├── get-order.ts
│   │   ├── list-orders.ts
│   │   ├── process-payment.ts
│   │   ├── ship-order.ts
│   │   ├── generate-receipt.ts
│   │   └── notify-customer.ts
│   ├── lib/
│   │   ├── dynamo.ts
│   │   ├── events.ts
│   │   └── types.ts
│   └── shared/
│       └── logger.ts
├── .github/
│   └── workflows/
│       └── deploy.yml
├── package.json
└── README.md
```

---

## Key Implementation

**src/handlers/create-order.ts:**

```typescript
import { APIGatewayProxyEvent, APIGatewayProxyResult } from "aws-lambda";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import { EventBridgeClient, PutEventsCommand } from "@aws-sdk/client-eventbridge";
import { randomUUID } from "crypto";

const docClient = DynamoDBDocumentClient.from(new DynamoDBClient({}));
const eb = new EventBridgeClient({});

export const handler = async (event: APIGatewayProxyEvent): Promise<APIGatewayProxyResult> => {
  const { items, shippingAddress } = JSON.parse(event.body!);
  const userId = event.requestContext.authorizer?.claims?.sub;
  const orderId = randomUUID();

  const order = {
    PK: `USER#${userId}`,
    SK: `ORDER#${orderId}`,
    orderId,
    userId,
    items,
    shippingAddress,
    status: "created",
    total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
    createdAt: new Date().toISOString(),
  };

  // Save to DynamoDB
  await docClient.send(new PutCommand({
    TableName: process.env.TABLE_NAME!,
    Item: order,
  }));

  // Publish event
  await eb.send(new PutEventsCommand({
    Entries: [{
      Source: "orders.api",
      DetailType: "OrderCreated",
      EventBusName: process.env.EVENT_BUS_NAME!,
      Detail: JSON.stringify({ orderId, userId, total: order.total, items }),
    }],
  }));

  return {
    statusCode: 201,
    body: JSON.stringify({ data: { orderId, status: "created", total: order.total } }),
  };
};
```

---

## Deploy

```bash
cd infra
npm install
npx cdk deploy --all
```

Output: API Gateway URL → test with curl:

```bash
curl -X POST https://abc123.execute-api.us-east-1.amazonaws.com/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":"p1","name":"Widget","price":1999,"quantity":2}],"shippingAddress":"123 Main St"}'
```

---

## What Makes This Portfolio-Worthy

- Complete event-driven architecture (not just CRUD)
- Infrastructure as Code (CDK — reproducible)
- Multiple AWS services working together
- Error handling with DLQ and Step Function retries
- Observability (CloudWatch + X-Ray)
- CI/CD pipeline deploys from GitHub Actions
- TypeScript throughout (Lambda handlers + CDK)
- Clean project structure with separation of concerns

---

## Track 3 Checklist ✅

- [ ] AWS account set up with CLI configured
- [ ] Understand IAM policies, roles, least privilege
- [ ] Lambda functions with proper error handling
- [ ] API Gateway with routes and authorization
- [ ] DynamoDB table with single-table design
- [ ] S3 buckets with presigned URLs
- [ ] Event-driven system (EventBridge + SQS/SNS)
- [ ] Step Functions workflow with retries
- [ ] CDK multi-stack with custom constructs
- [ ] CI/CD pipeline deploying CDK from GitHub Actions
- [ ] CloudWatch alarms + X-Ray tracing configured
- [ ] Complete serverless project deployed and working

---

**Congratulations!** You've built a production-grade serverless application on AWS. Your GitHub repo is your portfolio — share it in job applications.

Go back to the [Home](Home) page to explore other tracks.
