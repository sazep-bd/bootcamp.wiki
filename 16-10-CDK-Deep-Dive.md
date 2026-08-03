# 16.10 CDK Deep Dive

## Beyond Basics

Section 11.8 introduced CDK. This page covers production patterns — constructs, multi-stack, environments, testing, and best practices.

> **Video:** [AWS CDK — The Complete Guide](https://www.youtube.com/watch?v=T-H4nJQyMoI) — freeCodeCamp

> **Video:** [CDK Best Practices](https://www.youtube.com/watch?v=pahLm4v4pWI) — AWS re:Invent

---

## Project Structure

```
infra/
├── bin/
│   └── app.ts              (entry point — instantiates stacks)
├── lib/
│   ├── stacks/
│   │   ├── api-stack.ts    (Lambda + API Gateway)
│   │   ├── data-stack.ts   (DynamoDB + S3)
│   │   └── monitoring-stack.ts
│   ├── constructs/
│   │   ├── api-lambda.ts   (reusable Lambda construct)
│   │   └── secure-bucket.ts
│   └── config.ts           (environment-specific config)
├── test/
│   └── api-stack.test.ts
├── cdk.json
├── tsconfig.json
└── package.json
```

---

## Custom Constructs (Reusable)

```typescript
import { Construct } from "constructs";
import * as lambda from "aws-cdk-lib/aws-lambda";
import * as nodejs from "aws-cdk-lib/aws-lambda-nodejs";

export interface ApiLambdaProps {
  entry: string;
  environment?: Record<string, string>;
  timeout?: cdk.Duration;
  memorySize?: number;
}

export class ApiLambda extends Construct {
  public readonly function: lambda.Function;

  constructor(scope: Construct, id: string, props: ApiLambdaProps) {
    super(scope, id);

    this.function = new nodejs.NodejsFunction(this, "Handler", {
      entry: props.entry,
      runtime: lambda.Runtime.NODEJS_20_X,
      timeout: props.timeout ?? cdk.Duration.seconds(30),
      memorySize: props.memorySize ?? 256,
      environment: props.environment,
      bundling: {
        minify: true,
        sourceMap: true,
        externalModules: ["@aws-sdk/*"], // Use Lambda's built-in SDK
      },
    });
  }
}
```

---

## Multi-Stack Architecture

```typescript
// bin/app.ts
const app = new cdk.App();

const dataStack = new DataStack(app, "DataStack", { env });
const apiStack = new ApiStack(app, "ApiStack", {
  env,
  table: dataStack.table,    // Pass resources between stacks
  bucket: dataStack.bucket,
});
new MonitoringStack(app, "MonitoringStack", {
  env,
  apiFunction: apiStack.handler,
});
```

---

## Environment-Specific Config

```typescript
// lib/config.ts
interface EnvConfig {
  domainName: string;
  tableName: string;
  logLevel: string;
}

const configs: Record<string, EnvConfig> = {
  dev: { domainName: "dev-api.myapp.com", tableName: "orders-dev", logLevel: "debug" },
  prod: { domainName: "api.myapp.com", tableName: "orders-prod", logLevel: "info" },
};

export function getConfig(): EnvConfig {
  const stage = process.env.STAGE || "dev";
  return configs[stage];
}
```

Deploy per environment:
```bash
STAGE=dev cdk deploy --all
STAGE=prod cdk deploy --all
```

---

## CDK Testing

```typescript
import { Template } from "aws-cdk-lib/assertions";
import { ApiStack } from "../lib/stacks/api-stack";

test("creates Lambda function with correct config", () => {
  const app = new cdk.App();
  const stack = new ApiStack(app, "TestStack");
  const template = Template.fromStack(stack);

  template.hasResourceProperties("AWS::Lambda::Function", {
    Runtime: "nodejs20.x",
    Timeout: 30,
    MemorySize: 256,
  });

  template.resourceCountIs("AWS::DynamoDB::Table", 1);
  template.resourceCountIs("AWS::Lambda::Function", 4);
});
```

Run: `npm test`

---

## Key Commands

```bash
cdk synth       # Generate CloudFormation (review before deploy)
cdk diff        # Show what will change
cdk deploy      # Deploy to AWS
cdk destroy     # Delete all resources
cdk watch       # Auto-deploy on file changes (dev)
```

---

## Summary

- Custom Constructs encapsulate reusable patterns
- Multi-stack separates concerns (data, API, monitoring)
- Config per environment (dev/prod)
- CDK tests validate infrastructure before deploying
- `cdk watch` for rapid development iteration
- `NodejsFunction` auto-bundles TypeScript Lambda code

---

**Next:** [16.11 CI/CD on AWS →](16-11-CICD-on-AWS)
