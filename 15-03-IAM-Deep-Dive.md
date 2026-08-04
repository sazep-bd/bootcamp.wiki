# 15.3 IAM Deep Dive

## What is IAM?

**IAM** (Identity and Access Management) controls WHO can do WHAT on WHICH resources. Every AWS API call is checked against IAM policies.

> **Video:** [AWS IAM Explained — Everything You Need to Know](https://www.youtube.com/watch?v=iYAKlNnHj5E) — Be A Better Dev

> **Video:** [IAM Policies in 7 Minutes](https://www.youtube.com/watch?v=YQsK4MtsELU) — TechWorld with Nana

---

## Core Concepts

| Concept | What it is |
|---------|-----------|
| **User** | A person (you) with credentials |
| **Group** | Collection of users (e.g., "Developers") |
| **Role** | Identity assumed by services (Lambda, EC2) — no password |
| **Policy** | JSON document defining permissions |
| **Principal** | WHO is making the request (user, role, service) |
| **Action** | WHAT they're trying to do (s3:PutObject) |
| **Resource** | WHICH specific resource (arn:aws:s3:::my-bucket/*) |

---

## Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-bucket/*"
    },
    {
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "*"
    }
  ]
}
```

### Effect: Allow vs Deny

- **Allow** — grants permission
- **Deny** — explicitly blocks (overrides any Allow)
- No statement = implicit deny (denied by default)

---

## Principle of Least Privilege

Give only the permissions needed — nothing more.

```json
// ✗ Bad: full access to everything
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}

// ✓ Good: only what the Lambda needs
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:Query"
  ],
  "Resource": "arn:aws:dynamodb:us-east-1:123456789:table/Orders"
}
```

---

## IAM Roles for Services

Lambda, ECS, EC2 don't use access keys. They **assume a role**:

```typescript
// CDK: Create a role for Lambda
const lambdaRole = new iam.Role(this, "ApiRole", {
  assumedBy: new iam.ServicePrincipal("lambda.amazonaws.com"),
});

// Grant specific permissions
table.grantReadWriteData(lambdaRole);  // DynamoDB
bucket.grantRead(lambdaRole);          // S3 read only
```

> **Note:** CDK's `grant*` methods are the easiest way to manage permissions. `table.grantReadWriteData(lambda)` generates the correct policy automatically — you never write JSON by hand.

---

## Common Permission Patterns

```typescript
// Lambda can read/write DynamoDB
table.grantReadWriteData(lambdaFunction);

// Lambda can publish to SNS
topic.grantPublish(lambdaFunction);

// Lambda can send messages to SQS
queue.grantSendMessages(lambdaFunction);

// Lambda can read from S3
bucket.grantRead(lambdaFunction);

// Lambda can invoke another Lambda
targetLambda.grantInvoke(sourceLambda);

// Lambda gets basic execution role (CloudWatch Logs)
// This is automatic when you create a Lambda in CDK
```

---

## Debugging Permission Errors

The error you'll see:

```
AccessDeniedException: User: arn:aws:iam::123456789:role/MyLambdaRole
is not authorized to perform: dynamodb:PutItem on resource: arn:aws:dynamodb:...
```

**How to fix:**
1. Read the error — it tells you exactly what action and resource
2. Add that action to the role's policy
3. In CDK: use `table.grantReadWriteData(lambda)` instead of manual policies
4. Redeploy: `cdk deploy`

---

## Summary

- IAM controls all access to AWS resources
- Policies define Allow/Deny for Actions on Resources
- Roles are for services (Lambda, EC2) — no credentials to manage
- Use CDK `grant*` methods — easier and safer than manual JSON
- Least privilege: give only what's needed
- Read error messages carefully — they tell you exactly what permission is missing

---

**Next:** [16.4 Lambda Deep Dive →](15-04-Lambda-Deep-Dive)
