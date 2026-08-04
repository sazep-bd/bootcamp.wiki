# 15.7 S3 and CloudFront

## S3 (Simple Storage Service)

S3 stores files (objects) — images, videos, documents, build artifacts, backups. Virtually unlimited storage.

> **Video:** [S3 Complete Guide](https://www.youtube.com/watch?v=tfU0JEZjcsg) — Be A Better Dev

---

## CDK: S3 Bucket

```typescript
import * as s3 from "aws-cdk-lib/aws-s3";

const bucket = new s3.Bucket(this, "UploadsBucket", {
  bucketName: "myapp-uploads-prod",
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
  lifecycleRules: [
    { expiration: cdk.Duration.days(90), prefix: "tmp/" }, // Auto-delete tmp after 90 days
  ],
  cors: [{
    allowedMethods: [s3.HttpMethods.PUT, s3.HttpMethods.GET],
    allowedOrigins: ["https://myapp.com"],
    allowedHeaders: ["*"],
  }],
  removalPolicy: cdk.RemovalPolicy.RETAIN,
});
```

---

## Presigned URLs (Secure Uploads/Downloads)

Generate a temporary URL that allows upload/download without exposing credentials:

```typescript
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";

// Generate upload URL (client uploads directly to S3)
const uploadUrl = await getSignedUrl(s3Client, new PutObjectCommand({
  Bucket: "myapp-uploads",
  Key: `uploads/${userId}/${filename}`,
  ContentType: "image/jpeg",
}), { expiresIn: 300 }); // 5 minutes

// Generate download URL
const downloadUrl = await getSignedUrl(s3Client, new GetObjectCommand({
  Bucket: "myapp-uploads",
  Key: `uploads/${userId}/${filename}`,
}), { expiresIn: 3600 }); // 1 hour
```

---

## CloudFront CDN

Serve S3 content globally via edge locations (fast everywhere):

```typescript
import * as cloudfront from "aws-cdk-lib/aws-cloudfront";
import * as origins from "aws-cdk-lib/aws-cloudfront-origins";

const distribution = new cloudfront.Distribution(this, "CDN", {
  defaultBehavior: {
    origin: origins.S3BucketOrigin.withOriginAccessControl(bucket),
    viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
    cachePolicy: cloudfront.CachePolicy.CACHING_OPTIMIZED,
  },
  domainNames: ["cdn.myapp.com"],
  certificate: acmCertificate,
});
```

---

## Summary

- S3 for file storage (unlimited, cheap, durable)
- Presigned URLs for secure direct uploads from the client
- CloudFront CDN for global, fast content delivery
- Lifecycle rules auto-clean temporary files
- CORS configuration for browser-based uploads

---

**Next:** [16.8 Event-Driven Architecture →](15-08-Event-Driven-Architecture)
