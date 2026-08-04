# 11.9 Monitoring and Logging

## Why Monitor?

Your app is live — you need to know when things break, slow down, or run out of resources.

---

## CloudWatch Logs

All AWS services send logs to CloudWatch:

```bash
# View Lambda logs
aws logs tail /aws/lambda/blog-api --follow

# View ECS/Fargate logs
aws logs tail /ecs/blog-api --follow
```

### Structured Logging in Your App

```javascript
// Use JSON logging for easy CloudWatch parsing
const log = (level, message, data = {}) => {
  console.log(JSON.stringify({
    level,
    message,
    timestamp: new Date().toISOString(),
    ...data,
  }));
};

log("info", "Request received", { method: "GET", path: "/api/posts" });
log("error", "Database connection failed", { error: err.message });
```

---

## CloudWatch Alarms

Get notified when something goes wrong:

1. CloudWatch → Alarms → Create Alarm
2. Select metric (e.g., Lambda errors, API latency, CPU usage)
3. Set threshold (e.g., errors > 5 in 5 minutes)
4. Notification: Send to SNS topic → your email

### Common Alarms

| What to monitor | Threshold |
|----------------|-----------|
| Lambda errors | > 5 per 5 minutes |
| API 5xx responses | > 1% of requests |
| API latency (p95) | > 3 seconds |
| RDS CPU | > 80% for 5 minutes |
| RDS storage | < 20% free |

---

## CloudWatch Dashboards

Create a visual dashboard:

1. CloudWatch → Dashboards → Create
2. Add widgets: graphs, numbers, logs
3. Include: request count, error rate, latency, database connections

---

## Log Insights (Query Logs)

Search and analyze logs:

```
# Find all errors
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20

# API response times
fields @timestamp, @duration
| stats avg(@duration), max(@duration), p95(@duration) by bin(5m)
```

---

## Health Checks

Your app should expose a health endpoint:

```javascript
app.get("/health", async (req, res) => {
  try {
    await prisma.$queryRaw`SELECT 1`; // Check DB connection
    res.json({
      status: "healthy",
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
    });
  } catch {
    res.status(503).json({ status: "unhealthy" });
  }
});
```

ALB/ECS uses this to detect unhealthy containers and replace them.

---

## Section 11 Checklist ✅

- [ ] AWS account with IAM and billing alerts
- [ ] Domain purchased and DNS configured
- [ ] SSL certificate provisioned
- [ ] Frontend deployed to S3 + CloudFront
- [ ] API deployed to Lambda (serverless)
- [ ] Database on RDS
- [ ] API deployed to Fargate (container)
- [ ] Infrastructure defined with CDK
- [ ] Monitoring and alerting configured

---

**Next:** [13.1 Application Architecture →](13-01-Application-Architecture)
