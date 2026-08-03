# 11.5 Serverless with Lambda + API Gateway

## What is Serverless?

**Serverless** means you deploy code without managing servers. AWS runs your code on demand and you only pay for what you use.

> **Video:** [Serverless Computing in 100 Seconds](https://www.youtube.com/watch?v=W_VV2Fx32_Y) — Fireship

> **Video:** [AWS Lambda Tutorial](https://www.youtube.com/watch?v=eOBq__h4OJ4) — Be A Better Dev

> **Note:** "Serverless" is a marketing term — there ARE servers, you just don't manage them. AWS handles provisioning, scaling, patching, and availability. You upload a function, define a trigger (HTTP request, schedule, file upload), and AWS runs it. The tradeoff: you give up control of the runtime environment in exchange for zero ops work.

| | Traditional Server | Serverless |
|---|---|---|
| You manage | Server, OS, scaling | Just your code |
| Cost | Pay 24/7 | Pay per request |
| Scaling | Manual/auto-scaling config | Automatic |
| Best for | High-traffic, long-running | APIs, event processing |

---

## AWS Lambda

Lambda runs your code in response to events (HTTP requests, schedules, file uploads, etc.).

- Supports Node.js, Python, Java, Go, and more
- Runs for up to 15 minutes per invocation
- Scales automatically (thousands of concurrent executions)
- Free tier: 1 million requests/month

---

## API Gateway

API Gateway creates HTTP endpoints that trigger Lambda functions:

```
Browser → API Gateway → Lambda → Database
         (HTTPS URL)    (your code)
```

---

## Deploying Express to Lambda

Use the `serverless-http` adapter to run Express on Lambda:

```bash
npm install serverless-http
```

**src/lambda.js:**

```javascript
import serverless from "serverless-http";
import app from "./app.js";

export const handler = serverless(app);
```

This wraps your entire Express app as a Lambda function.

---

## Deploying with AWS CDK

We'll use CDK (covered in 11.8) but here's the concept:

```
1. Package your code into a .zip or Docker image
2. Create a Lambda function pointing to your code
3. Create an API Gateway that routes to the Lambda
4. Map your custom domain to the API Gateway
```

---

## Manual Deployment (AWS CLI)

```bash
# Zip your code
zip -r function.zip src/ node_modules/ package.json

# Create Lambda function
aws lambda create-function \
  --function-name blog-api \
  --runtime nodejs20.x \
  --handler src/lambda.handler \
  --zip-file fileb://function.zip \
  --role arn:aws:iam::123456789:role/lambda-exec-role

# Create API Gateway
aws apigatewayv2 create-api \
  --name blog-api \
  --protocol-type HTTP \
  --target arn:aws:lambda:us-east-1:123456789:function:blog-api
```

---

## Environment Variables

Set via AWS Console or CLI:

```bash
aws lambda update-function-configuration \
  --function-name blog-api \
  --environment "Variables={DATABASE_URL=postgresql://...,JWT_SECRET=...}"
```

---

## Cold Starts

Lambda functions "sleep" when unused. The first request after sleep takes longer (cold start). Mitigation:
- Use smaller packages (fewer dependencies)
- Use Provisioned Concurrency for critical functions
- Keep functions warm with scheduled pings

---

## Summary

- Lambda runs code without server management
- API Gateway provides HTTPS endpoints
- `serverless-http` wraps Express for Lambda
- Pay only for actual requests
- Great for APIs with variable traffic
- Cold starts are the main tradeoff

---

**Next:** [11.6 Database with RDS →](11-06-Database-with-RDS)
