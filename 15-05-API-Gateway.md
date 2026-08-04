# 15.5 API Gateway

## What is API Gateway?

API Gateway creates HTTP endpoints that route to Lambda functions. It handles routing, authorization, throttling, and CORS so your Lambda focuses on business logic.

> **Video:** [AWS API Gateway Tutorial](https://www.youtube.com/watch?v=XwfpPEFHKtQ) — Be A Better Dev

---

## REST API vs HTTP API

| Feature | REST API | HTTP API |
|---------|----------|----------|
| Cost | $3.50/million | $1.00/million |
| Latency | Higher | Lower |
| Features | Full (caching, WAF, usage plans) | Basic (simpler, faster) |
| Auth | IAM, Cognito, Lambda authorizers | IAM, JWT, Lambda |
| Use case | Public APIs, enterprise | Internal APIs, microservices |

**Recommendation:** Use HTTP API unless you need REST-specific features.

---

## CDK: HTTP API + Lambda

```typescript
import * as apigatewayv2 from "aws-cdk-lib/aws-apigatewayv2";
import * as integrations from "aws-cdk-lib/aws-apigatewayv2-integrations";

// HTTP API
const httpApi = new apigatewayv2.HttpApi(this, "BlogApi", {
  apiName: "blog-api",
  corsPreflight: {
    allowOrigins: ["http://localhost:3000", "https://myapp.com"],
    allowMethods: [apigatewayv2.CorsHttpMethod.ANY],
    allowHeaders: ["Content-Type", "Authorization"],
  },
});

// Routes
httpApi.addRoutes({
  path: "/posts",
  methods: [apigatewayv2.HttpMethod.GET],
  integration: new integrations.HttpLambdaIntegration("GetPosts", getPostsFn),
});

httpApi.addRoutes({
  path: "/posts",
  methods: [apigatewayv2.HttpMethod.POST],
  integration: new integrations.HttpLambdaIntegration("CreatePost", createPostFn),
});

httpApi.addRoutes({
  path: "/posts/{id}",
  methods: [apigatewayv2.HttpMethod.GET],
  integration: new integrations.HttpLambdaIntegration("GetPost", getPostFn),
});

httpApi.addRoutes({
  path: "/posts/{id}",
  methods: [apigatewayv2.HttpMethod.DELETE],
  integration: new integrations.HttpLambdaIntegration("DeletePost", deletePostFn),
});
```

---

## JWT Authorizer

```typescript
import * as authorizers from "aws-cdk-lib/aws-apigatewayv2-authorizers";

const jwtAuthorizer = new authorizers.HttpJwtAuthorizer("JwtAuth", "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_abc123", {
  jwtAudience: ["your-client-id"],
});

// Protected route
httpApi.addRoutes({
  path: "/posts",
  methods: [apigatewayv2.HttpMethod.POST],
  authorizer: jwtAuthorizer,
  integration: new integrations.HttpLambdaIntegration("CreatePost", createPostFn),
});
```

---

## Custom Domain

```typescript
const domainName = new apigatewayv2.DomainName(this, "Domain", {
  domainName: "api.myapp.com",
  certificate: acmCertificate,
});

httpApi.addStage("prod", {
  stageName: "prod",
  autoDeploy: true,
  domainMapping: { domainName },
});
```

---

## Summary

- API Gateway maps HTTP routes to Lambda functions
- HTTP API is cheaper and faster (use by default)
- REST API for public APIs needing caching/WAF
- JWT authorizers for protected routes
- Custom domains with ACM certificates
- CDK defines routes declaratively

---

**Next:** [16.6 DynamoDB →](15-06-DynamoDB)
