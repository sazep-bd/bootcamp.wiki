# 11.8 Infrastructure as Code with CDK

## What is IaC?

**Infrastructure as Code** means defining your cloud resources in code files (not by clicking in the AWS Console). Benefits:
- Reproducible — deploy the same setup in minutes
- Version controlled — track changes in Git
- Reviewable — PRs for infrastructure changes
- Reusable — templates for new projects

> **Video:** [Infrastructure as Code Explained](https://www.youtube.com/watch?v=POPP2WTJ8es) — IBM Technology

> **Video:** [AWS CDK Crash Course](https://www.youtube.com/watch?v=T-H4nJQyMoI) — freeCodeCamp

> **Note:** CDK compiles to CloudFormation (AWS's native IaC service written in YAML/JSON). The advantage of CDK over raw CloudFormation: you get loops, conditionals, type safety, and code reuse — all the benefits of a real programming language. It's also the direction AWS is investing in most heavily.

---

## What is AWS CDK?

**CDK** (Cloud Development Kit) lets you define AWS resources using TypeScript/JavaScript (or Python, Java, etc.). It's higher-level than raw CloudFormation.

---

## Setup

```bash
npm install -g aws-cdk
mkdir infra && cd infra
cdk init app --language typescript
```

---

## Example: Deploy API + Database

**lib/blog-stack.ts:**

```typescript
import * as cdk from "aws-cdk-lib";
import * as lambda from "aws-cdk-lib/aws-lambda";
import * as apigateway from "aws-cdk-lib/aws-apigatewayv2";
import * as rds from "aws-cdk-lib/aws-rds";
import * as ec2 from "aws-cdk-lib/aws-ec2";

export class BlogStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string) {
    super(scope, id);

    // VPC
    const vpc = new ec2.Vpc(this, "BlogVpc", { maxAzs: 2 });

    // Database
    const database = new rds.DatabaseInstance(this, "BlogDb", {
      engine: rds.DatabaseInstanceEngine.postgres({ version: rds.PostgresEngineVersion.VER_16 }),
      instanceType: ec2.InstanceType.of(ec2.InstanceClass.T3, ec2.InstanceSize.MICRO),
      vpc,
      databaseName: "blog",
    });

    // Lambda function
    const api = new lambda.Function(this, "BlogApi", {
      runtime: lambda.Runtime.NODEJS_20_X,
      handler: "src/lambda.handler",
      code: lambda.Code.fromAsset("../dist"),
      environment: {
        DATABASE_URL: database.instanceEndpoint.socketAddress,
      },
      vpc,
    });

    // Allow Lambda to access RDS
    database.connections.allowDefaultPortFrom(api);
  }
}
```

---

## CDK Commands

| Command | Purpose |
|---------|---------|
| `cdk synth` | Generate CloudFormation template |
| `cdk diff` | Show changes vs deployed |
| `cdk deploy` | Deploy to AWS |
| `cdk destroy` | Delete all resources |

---

## Deploy

```bash
cdk deploy
```

CDK creates all resources: VPC, database, Lambda, API Gateway — in one command.

---

## Summary

- CDK defines infrastructure in TypeScript
- Version-controlled, reproducible deployments
- Higher-level than CloudFormation (less YAML, more logic)
- `cdk deploy` creates everything, `cdk destroy` removes it
- Industry standard for professional AWS projects

---

**Next:** [11.9 Monitoring and Logging →](11-09-Monitoring-and-Logging)
