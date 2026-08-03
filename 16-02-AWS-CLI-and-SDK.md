# 16.2 AWS CLI and SDK

## AWS CLI (Command Line Interface)

The CLI lets you manage AWS resources from your terminal — faster than clicking through the console.

> **Video:** [AWS CLI Complete Guide](https://www.youtube.com/watch?v=sLtf7bSGPuA) — Be A Better Dev

---

## Installation & Configuration

```bash
brew install awscli   # macOS
aws --version         # Verify

aws configure
# AWS Access Key ID: AKIA...
# AWS Secret Access Key: wJal...
# Default region: us-east-1
# Default output format: json
```

### Multiple Profiles

```bash
aws configure --profile dev
aws configure --profile prod

# Use a specific profile
aws s3 ls --profile dev

# Or set environment variable
export AWS_PROFILE=dev
```

---

## Common CLI Commands

```bash
# Identity
aws sts get-caller-identity

# S3
aws s3 ls                            # List buckets
aws s3 mb s3://my-bucket             # Create bucket
aws s3 cp file.txt s3://my-bucket/   # Upload
aws s3 sync ./dist s3://my-bucket/   # Sync folder

# Lambda
aws lambda list-functions
aws lambda invoke --function-name my-func output.json
aws lambda update-function-code --function-name my-func --zip-file fileb://function.zip

# DynamoDB
aws dynamodb list-tables
aws dynamodb scan --table-name Users
aws dynamodb put-item --table-name Users --item '{"id":{"S":"1"},"name":{"S":"Alice"}}'

# CloudFormation / CDK
aws cloudformation list-stacks
aws cloudformation describe-stack-events --stack-name MyStack

# Logs
aws logs tail /aws/lambda/my-func --follow
```

---

## AWS SDK for JavaScript (v3)

The SDK lets your Node.js code interact with AWS services programmatically.

```bash
npm install @aws-sdk/client-s3 @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb @aws-sdk/client-lambda
```

> **Video:** [AWS SDK v3 for JavaScript](https://www.youtube.com/watch?v=5kMm3VFM8RM) — Be A Better Dev

### S3 Example

```typescript
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "us-east-1" });

// Upload a file
await s3.send(new PutObjectCommand({
  Bucket: "my-bucket",
  Key: "uploads/photo.jpg",
  Body: fileBuffer,
  ContentType: "image/jpeg",
}));

// Download a file
const response = await s3.send(new GetObjectCommand({
  Bucket: "my-bucket",
  Key: "uploads/photo.jpg",
}));
const body = await response.Body?.transformToString();
```

### DynamoDB Example

```typescript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand, GetCommand, QueryCommand } from "@aws-sdk/lib-dynamodb";

const client = new DynamoDBClient({ region: "us-east-1" });
const docClient = DynamoDBDocumentClient.from(client);

// Put item
await docClient.send(new PutCommand({
  TableName: "Users",
  Item: { id: "user-1", name: "Alice", email: "alice@test.com", createdAt: Date.now() },
}));

// Get item
const { Item } = await docClient.send(new GetCommand({
  TableName: "Users",
  Key: { id: "user-1" },
}));

// Query (with sort key)
const { Items } = await docClient.send(new QueryCommand({
  TableName: "Orders",
  KeyConditionExpression: "userId = :uid",
  ExpressionAttributeValues: { ":uid": "user-1" },
}));
```

---

## Credentials Best Practices

| Environment | How to authenticate |
|-------------|-------------------|
| Local dev | `aws configure` (access keys in `~/.aws/credentials`) |
| Lambda | Automatic (execution role — no keys needed) |
| EC2/Fargate | Instance/task role (no keys needed) |
| CI/CD (GitHub Actions) | OIDC federation or secrets |

> **Note:** Never hardcode credentials in code. The SDK automatically reads from environment variables, `~/.aws/credentials`, or IAM roles depending on where the code runs.

---

## Summary

- AWS CLI manages resources from terminal (`aws s3 ls`, `aws lambda invoke`)
- AWS SDK v3 is modular — install only the clients you need
- Use profiles for multiple accounts (dev/prod)
- Credentials: access keys locally, IAM roles in production
- SDK auto-discovers credentials from the environment

---

**Next:** [16.3 IAM Deep Dive →](16-03-IAM-Deep-Dive)
