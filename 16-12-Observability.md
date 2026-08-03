# 16.12 Observability

## The Three Pillars

| Pillar | What it answers | AWS Service |
|--------|----------------|-------------|
| **Logs** | What happened? | CloudWatch Logs |
| **Metrics** | How is it performing? | CloudWatch Metrics |
| **Traces** | Where is the bottleneck? | X-Ray |

> **Video:** [AWS Observability — CloudWatch & X-Ray](https://www.youtube.com/watch?v=or7uFFyHP60) — Be A Better Dev

---

## CloudWatch Logs

Every Lambda automatically logs to CloudWatch. Structure your logs:

```typescript
const log = (level: string, message: string, data?: object) => {
  console.log(JSON.stringify({ level, message, timestamp: new Date().toISOString(), ...data }));
};

log("info", "Order created", { orderId: "123", userId: "user-1" });
log("error", "Payment failed", { orderId: "123", error: "Card declined" });
```

**Query with Log Insights:**
```
fields @timestamp, @message
| filter level = "error"
| sort @timestamp desc
| limit 50
```

---

## CloudWatch Metrics and Alarms

```typescript
import * as cloudwatch from "aws-cdk-lib/aws-cloudwatch";
import * as actions from "aws-cdk-lib/aws-cloudwatch-actions";

// Alarm when Lambda errors exceed threshold
const errorAlarm = new cloudwatch.Alarm(this, "ErrorAlarm", {
  metric: lambdaFn.metricErrors({ period: cdk.Duration.minutes(5) }),
  threshold: 5,
  evaluationPeriods: 1,
  alarmDescription: "Lambda errors > 5 in 5 minutes",
});

// Notify via SNS
errorAlarm.addAlarmAction(new actions.SnsAction(alertTopic));
```

---

## X-Ray Tracing

Traces requests across multiple services (Lambda → DynamoDB → S3):

```typescript
// Enable in CDK
const fn = new lambda.Function(this, "Api", {
  tracing: lambda.Tracing.ACTIVE,
  // ...
});
```

```typescript
// In Lambda code — wrap SDK clients
import { captureAWSv3Client } from "aws-xray-sdk-core";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const client = captureAWSv3Client(new DynamoDBClient({}));
// Now all DynamoDB calls appear in X-Ray traces
```

X-Ray shows a service map: which service called which, latency at each hop, errors.

---

## Dashboard

```typescript
const dashboard = new cloudwatch.Dashboard(this, "AppDashboard", {
  dashboardName: "MyApp-Production",
});

dashboard.addWidgets(
  new cloudwatch.GraphWidget({
    title: "API Latency (p95)",
    left: [apiGw.metricLatency({ statistic: "p95" })],
  }),
  new cloudwatch.GraphWidget({
    title: "Lambda Errors",
    left: [lambdaFn.metricErrors()],
  }),
  new cloudwatch.SingleValueWidget({
    title: "Total Invocations (24h)",
    metrics: [lambdaFn.metricInvocations({ period: cdk.Duration.days(1) })],
  }),
);
```

---

## Summary

- Structured JSON logs for easy querying in Log Insights
- CloudWatch Alarms notify you when things break (before users report)
- X-Ray traces requests across services (find bottlenecks)
- Dashboards give real-time visibility into system health
- All configured in CDK — deploy monitoring with your app

---

**Next:** [16.13 Project: Serverless Application →](16-13-Project-Serverless-App)
