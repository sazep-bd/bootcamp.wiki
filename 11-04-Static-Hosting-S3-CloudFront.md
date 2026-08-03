# 11.4 Static Hosting with S3 + CloudFront

## Overview

Deploy your React frontend (or any static site) to AWS:
- **S3** stores the files
- **CloudFront** serves them globally via CDN (fast everywhere)
- **Route 53** connects your custom domain
- **ACM** provides HTTPS

---

## Step 1: Build Your App

```bash
cd blog-frontend
npm run build   # Creates dist/ folder
```

---

## Step 2: Create S3 Bucket

```bash
aws s3 mb s3://myapp-frontend --region us-east-1
```

Upload the build:
```bash
aws s3 sync dist/ s3://myapp-frontend --delete
```

---

## Step 3: Create CloudFront Distribution

1. AWS Console → CloudFront → Create Distribution
2. Origin domain: Select your S3 bucket
3. Origin access: **Origin Access Control (OAC)** — create new
4. Viewer protocol policy: **Redirect HTTP to HTTPS**
5. Alternate domain names (CNAMEs): `myapp.com`, `www.myapp.com`
6. SSL Certificate: Select your ACM certificate
7. Default root object: `index.html`
8. Create distribution

### Handle SPA Routing

For React Router to work, add a custom error response:

1. CloudFront → Error Pages → Create custom error response
2. HTTP error code: `403`
3. Customize error response: Yes
4. Response page path: `/index.html`
5. HTTP response code: `200`
6. Repeat for `404`

---

## Step 4: Connect Domain

In Route 53, add:
```
myapp.com       A    ALIAS → d1234.cloudfront.net
www.myapp.com   A    ALIAS → d1234.cloudfront.net
```

---

## Step 5: Deploy Script

Add to `package.json`:

```json
"scripts": {
  "deploy": "npm run build && aws s3 sync dist/ s3://myapp-frontend --delete && aws cloudfront create-invalidation --distribution-id E1234 --paths '/*'"
}
```

The invalidation clears CloudFront's cache so new changes appear immediately.

---

## CI/CD Deployment

```yaml
- name: Deploy to S3
  run: aws s3 sync dist/ s3://myapp-frontend --delete

- name: Invalidate CloudFront
  run: aws cloudfront create-invalidation --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} --paths "/*"
```

---

## Summary

- S3 stores static files cheaply and reliably
- CloudFront CDN delivers content globally with low latency
- Custom domain + HTTPS with Route 53 + ACM
- SPA routing requires custom error pages (403/404 → index.html)
- Deploy with `aws s3 sync` + CloudFront invalidation

---

**Next:** [11.5 Serverless with Lambda + API Gateway →](11-05-Serverless-Lambda-API-Gateway)
