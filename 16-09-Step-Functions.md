# 16.9 Step Functions

## What are Step Functions?

Step Functions orchestrate multi-step workflows as visual state machines. When a process has multiple steps, retries, conditional logic, or parallel branches — use Step Functions instead of chaining Lambdas.

> **Video:** [AWS Step Functions Tutorial](https://www.youtube.com/watch?v=s0XFX3WHg0w) — Be A Better Dev

---

## When to Use

| Scenario | Without Step Functions | With Step Functions |
|----------|----------------------|-------------------|
| Order processing | Lambda calls Lambda calls Lambda (fragile) | State machine handles flow + retries |
| Data pipeline | Manual orchestration, cron jobs | Visual workflow with error handling |
| Approval workflows | Custom state management in DB | Built-in wait/callback states |

---

## CDK: Define a State Machine

```typescript
import * as sfn from "aws-cdk-lib/aws-stepfunctions";
import * as tasks from "aws-cdk-lib/aws-stepfunctions-tasks";

// Steps
const validateOrder = new tasks.LambdaInvoke(this, "ValidateOrder", {
  lambdaFunction: validateFn,
  resultPath: "$.validation",
});

const processPayment = new tasks.LambdaInvoke(this, "ProcessPayment", {
  lambdaFunction: paymentFn,
  resultPath: "$.payment",
});

const shipOrder = new tasks.LambdaInvoke(this, "ShipOrder", {
  lambdaFunction: shipFn,
});

const notifyCustomer = new tasks.LambdaInvoke(this, "NotifyCustomer", {
  lambdaFunction: notifyFn,
});

const orderFailed = new sfn.Fail(this, "OrderFailed", {
  cause: "Payment failed",
});

// Flow with error handling
const definition = validateOrder
  .next(new sfn.Choice(this, "IsValid?")
    .when(sfn.Condition.booleanEquals("$.validation.Payload.valid", true), processPayment
      .addRetry({ maxAttempts: 3, backoffRate: 2 })
      .addCatch(orderFailed)
      .next(shipOrder)
      .next(notifyCustomer)
    )
    .otherwise(orderFailed)
  );

new sfn.StateMachine(this, "OrderWorkflow", {
  definitionBody: sfn.DefinitionBody.fromChainable(definition),
  timeout: cdk.Duration.minutes(5),
});
```

---

## Key States

| State | Purpose |
|-------|---------|
| **Task** | Execute a Lambda, call an API, write to DynamoDB |
| **Choice** | Branch based on conditions (if/else) |
| **Parallel** | Run multiple branches simultaneously |
| **Wait** | Pause for a duration or until a timestamp |
| **Fail/Succeed** | Terminal states |
| **Map** | Loop over an array (parallel forEach) |

---

## Error Handling and Retries

```typescript
processPayment.addRetry({
  errors: ["PaymentTimeoutError"],
  maxAttempts: 3,
  interval: cdk.Duration.seconds(5),
  backoffRate: 2, // 5s, 10s, 20s
});

processPayment.addCatch(handlePaymentFailure, {
  errors: ["States.ALL"],
  resultPath: "$.error",
});
```

---

## Summary

- Step Functions orchestrate complex workflows visually
- Built-in retries, error handling, timeouts, parallel execution
- Better than Lambda-to-Lambda chains (visible, debuggable, reliable)
- CDK defines the state machine in TypeScript
- Use for: order processing, data pipelines, approval flows

---

**Next:** [16.10 CDK Deep Dive →](16-10-CDK-Deep-Dive)
