# 16.4 Lambda Deep Dive

## Beyond the Basics

Section 11.5 introduced Lambda. This page covers what you need to build production Lambda functions — handlers, context, layers, environment, cold starts, versioning, and testing.

> **Video:** [AWS Lambda Full Course — Serverless](https://www.youtube.com/watch?v=eOBq__h4OJ4) — Be A Better Dev

> **Video:** [Lambda Under the Hood](https://www.youtube.com/watch?v=xmacMfbrG28) — AWS re:Invent

---

## Lambda Handler (TypeScript)

```typescript
import { APIGatewayProxyEvent, APIGatewayProxyResult, Context } from "aws-lambda";

export const handler = async (
  event: APIGatewayProxyEvent,
  context: Context
): Promise<APIGatewayProxyResult> => {
  console.log("Request:", JSON.stringify(event, null, 2));

  const body = JSON.parse(event.body || "{}");
  const userId = event.pathParameters?.id;
  const queryParam = event.queryStringParameters?.page;

  return {
    statusCode: 200,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: "Hello", userId }),
  };
};
```

### Event Sources and Their Shapes

| Trigger | Event Type | Key Properties |
|---------|-----------|---------------|
| API Gateway | `APIGatewayProxyEvent` | `body`, `pathParameters`, `queryStringParameters`, `headers` |
| S3 | `S3Event` | `Records[].s3.bucket.name`, `Records[].s3.object.key` |
| SQS | `SQSEvent` | `Records[].body` |
| EventBridge | `EventBridgeEvent` | `detail`, `source`, `detail-type` |
| DynamoDB Streams | `DynamoDBStreamEvent` | `Records[].dynamodb.NewImage` |
| Scheduled (cron) | `ScheduledEvent` | `time`, `resources` |

---

## Environment Variables

```typescript
// Set in CDK
const fn = new lambda.Function(this, "Api", {
  runtime: lambda.Runtime.NODEJS_20_X,
  handler: "index.handler",
  code: lambda.Code.fromAsset("dist"),
  environment: {
    TABLE_NAME: table.tableName,
    STAGE: "production",
    LOG_LEVEL: "info",
  },
});

// Read in Lambda code
const tableName = process.env.TABLE_NAME!;
const stage = process.env.STAGE!;
```

---

## Cold Starts

When Lambda hasn't been invoked recently, the first request takes longer (initializes the runtime):

```
Cold start:  Init (500-3000ms) + Execute (50ms) = ~1-3s
Warm:        Execute only (50ms)
```

### Mitigation Strategies

```typescript
// 1. Keep function small (fewer dependencies = faster init)
// 2. Initialize SDK clients OUTSIDE the handler
const docClient = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  // docClient is reused across warm invocations
  const { Item } = await docClient.send(new GetCommand({ ... }));
};

// 3. Use Provisioned Concurrency (for critical APIs)
const alias = fn.addAlias("live");
new lambda.AutoScaling(this, "Scaling", {
  alias,
  minCapacity: 1,  // Always 1 warm instance
  maxCapacity: 10,
});
```

---

## Lambda Layers (Shared Code)

Package shared dependencies separately (avoids re-uploading 50MB on every deploy):

```typescript
const sharedLayer = new lambda.LayerVersion(this, "SharedLayer", {
  code: lambda.Code.fromAsset("layers/shared"),
  compatibleRuntimes: [lambda.Runtime.NODEJS_20_X],
  description: "Shared utilities and SDK clients",
});

const fn = new lambda.Function(this, "Api", {
  // ...
  layers: [sharedLayer],
});
```

---

## Versioning and Aliases

```typescript
// Each deploy creates a new version
const version = fn.currentVersion;

// Aliases point to versions (like git tags)
const liveAlias = new lambda.Alias(this, "Live", {
  aliasName: "live",
  version,
});

// API Gateway points to the alias (not the function directly)
// This enables blue-green deployments
```

---

## Error Handling

```typescript
export const handler = async (event: APIGatewayProxyEvent) => {
  try {
    const body = JSON.parse(event.body || "{}");
    const result = await processOrder(body);
    return { statusCode: 201, body: JSON.stringify(result) };
  } catch (error) {
    console.error("Error:", error);

    if (error instanceof ValidationError) {
      return { statusCode: 400, body: JSON.stringify({ error: error.message }) };
    }
    if (error instanceof NotFoundError) {
      return { statusCode: 404, body: JSON.stringify({ error: error.message }) };
    }

    return { statusCode: 500, body: JSON.stringify({ error: "Internal server error" }) };
  }
};
```

---

## Local Testing

```bash
# Invoke locally with SAM CLI
sam local invoke MyFunction --event events/api-event.json

# Or just run the handler directly
npx tsx test-local.ts
```

**test-local.ts:**
```typescript
import { handler } from "./src/handlers/api";

const event = {
  httpMethod: "GET",
  pathParameters: { id: "123" },
  queryStringParameters: { page: "1" },
  body: null,
  headers: {},
} as any;

const result = await handler(event, {} as any);
console.log(result);
```

---

## Summary

- Handler receives `event` (input) and returns a response
- Different triggers have different event shapes (API GW, SQS, S3, etc.)
- Initialize SDK clients outside the handler (reused on warm starts)
- Environment variables for config (table names, stages)
- Layers for shared dependencies
- Aliases enable blue-green deployments
- Handle errors gracefully with appropriate status codes

---

**Next:** [16.5 API Gateway →](16-05-API-Gateway)
