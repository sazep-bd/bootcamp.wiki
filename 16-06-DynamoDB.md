# 16.6 DynamoDB

## What is DynamoDB?

**DynamoDB** is a fully managed NoSQL database. It's serverless (no server to manage), scales automatically, and provides single-digit millisecond latency at any scale.

> **Video:** [DynamoDB — The Complete Guide](https://www.youtube.com/watch?v=2k2GINpO308) — Be A Better Dev

> **Video:** [DynamoDB in 15 Minutes](https://www.youtube.com/watch?v=OfZgHXsYqNE) — TechWorld with Nana

> **Note:** DynamoDB is NOT a relational database. You don't have JOINs, foreign keys, or flexible queries. You design your table around your access patterns FIRST, then store data to match. This is the biggest mental shift from PostgreSQL.

---

## Core Concepts

| Concept | What it is |
|---------|-----------|
| **Table** | A collection of items (like a SQL table) |
| **Item** | A single record (like a row) |
| **Attribute** | A field on an item (like a column) |
| **Partition Key (PK)** | Primary identifier — must be unique (or unique with SK) |
| **Sort Key (SK)** | Optional — enables range queries within a partition |
| **GSI** | Global Secondary Index — query by different attributes |

---

## Key Design

```
Table: Orders
  PK: userId      (who owns this order)
  SK: orderId     (which specific order)

This lets you:
  - Get one order:    PK = "user-1", SK = "order-abc"
  - Get all orders:   PK = "user-1" (query returns all SKeys)
  - Get recent orders: PK = "user-1", SK begins_with "2025-01"
```

---

## CDK: Create a Table

```typescript
import * as dynamodb from "aws-cdk-lib/aws-dynamodb";

const table = new dynamodb.Table(this, "OrdersTable", {
  tableName: "Orders",
  partitionKey: { name: "PK", type: dynamodb.AttributeType.STRING },
  sortKey: { name: "SK", type: dynamodb.AttributeType.STRING },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST, // Serverless pricing
  removalPolicy: cdk.RemovalPolicy.DESTROY, // Delete table on stack destroy (dev only)
});

// Global Secondary Index
table.addGlobalSecondaryIndex({
  indexName: "GSI1",
  partitionKey: { name: "GSI1PK", type: dynamodb.AttributeType.STRING },
  sortKey: { name: "GSI1SK", type: dynamodb.AttributeType.STRING },
});

// Grant Lambda access
table.grantReadWriteData(lambdaFunction);
```

---

## CRUD Operations (SDK v3)

```typescript
import { DynamoDBDocumentClient, PutCommand, GetCommand, QueryCommand, DeleteCommand, UpdateCommand } from "@aws-sdk/lib-dynamodb";

const docClient = DynamoDBDocumentClient.from(new DynamoDBClient({}));
const TABLE = process.env.TABLE_NAME!;

// CREATE
await docClient.send(new PutCommand({
  TableName: TABLE,
  Item: {
    PK: `USER#${userId}`,
    SK: `ORDER#${orderId}`,
    total: 4999,
    status: "pending",
    items: [{ productId: "prod-1", quantity: 2 }],
    createdAt: new Date().toISOString(),
  },
}));

// READ (single item)
const { Item } = await docClient.send(new GetCommand({
  TableName: TABLE,
  Key: { PK: `USER#${userId}`, SK: `ORDER#${orderId}` },
}));

// QUERY (all orders for a user)
const { Items } = await docClient.send(new QueryCommand({
  TableName: TABLE,
  KeyConditionExpression: "PK = :pk AND begins_with(SK, :prefix)",
  ExpressionAttributeValues: {
    ":pk": `USER#${userId}`,
    ":prefix": "ORDER#",
  },
  ScanIndexForward: false, // Newest first
  Limit: 20,
}));

// UPDATE
await docClient.send(new UpdateCommand({
  TableName: TABLE,
  Key: { PK: `USER#${userId}`, SK: `ORDER#${orderId}` },
  UpdateExpression: "SET #status = :status, updatedAt = :now",
  ExpressionAttributeNames: { "#status": "status" },
  ExpressionAttributeValues: { ":status": "shipped", ":now": new Date().toISOString() },
}));

// DELETE
await docClient.send(new DeleteCommand({
  TableName: TABLE,
  Key: { PK: `USER#${userId}`, SK: `ORDER#${orderId}` },
}));
```

---

## Single-Table Design

Instead of multiple tables (Users, Orders, Products), use ONE table with composite keys:

```
PK              | SK              | Data
USER#alice      | PROFILE         | { name: "Alice", email: "..." }
USER#alice      | ORDER#001       | { total: 4999, status: "shipped" }
USER#alice      | ORDER#002       | { total: 1299, status: "pending" }
PRODUCT#laptop  | METADATA        | { name: "Laptop Pro", price: 99900 }
PRODUCT#laptop  | REVIEW#r1       | { rating: 5, comment: "Great!" }
```

**Why single-table?**
- One table = one DynamoDB bill, one set of capacity
- Fewer network calls (get user + orders in one query)
- Industry standard for DynamoDB (see Alex DeBrie's book)

---

## Summary

- DynamoDB is serverless NoSQL — scales infinitely, millisecond latency
- Design keys around access patterns (not around entities)
- PK + SK enables one-to-many relationships
- GSIs enable querying by different attributes
- Single-table design is the industry standard
- Use `@aws-sdk/lib-dynamodb` for cleaner code (no type annotations on values)

---

**Next:** [16.7 S3 and CloudFront →](16-07-S3-and-CloudFront)
