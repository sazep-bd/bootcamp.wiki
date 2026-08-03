# 10.3 CD Pipeline

## Continuous Deployment

After CI passes, CD automatically deploys your application. We'll cover two deployment targets:
- **Vercel** — for Next.js apps (simplest)
- **AWS** — for full control (covered in Section 11)

---

## Deploy Next.js to Vercel

Vercel (made by the Next.js team) provides zero-config deployment:

1. Push your project to GitHub
2. Go to https://vercel.com → Import Project → Select your repo
3. Vercel auto-detects Next.js and deploys

**Every push to `main` → auto-deploys to production.**
**Every PR → gets a unique preview URL.**

### Environment Variables on Vercel

Vercel Dashboard → Project → Settings → Environment Variables

Add: `DATABASE_URL`, `AUTH_SECRET`, `GITHUB_ID`, etc.

---

## Deploy Express API (GitHub Actions → AWS)

**.github/workflows/deploy.yml:**

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci
      - run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to AWS
        run: |
          # Deploy steps depend on your hosting choice
          # Lambda: npx cdk deploy
          # Fargate: aws ecs update-service ...
          echo "Deploying to production..."
```

---

## Deployment Environments

Separate staging from production:

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    if: github.ref == 'refs/heads/develop'
    steps:
      - run: echo "Deploying to staging..."

  deploy-production:
    runs-on: ubuntu-latest
    environment: production
    if: github.ref == 'refs/heads/main'
    steps:
      - run: echo "Deploying to production..."
```

GitHub Environments allow:
- Environment-specific secrets
- Required reviewers (manual approval before deploying)
- Deployment history

---

## Rollback Strategy

If a deployment breaks production:

```bash
# Vercel: Instantly rollback to previous deployment
# Via Vercel dashboard → Deployments → promote previous

# AWS Lambda: Rollback to previous version
aws lambda update-alias --function-name my-api --name live --function-version 5

# Docker/Fargate: Deploy previous image tag
aws ecs update-service --service my-api --task-definition my-api:previous
```

---

## Complete CI/CD Flow

```
Developer pushes code
       │
       ▼
  ┌─────────┐
  │   CI    │ Lint → Test → Build
  └────┬────┘
       │ (passes)
       ▼
  ┌─────────┐
  │ Staging │ Auto-deploy to staging
  └────┬────┘
       │ (manual approval)
       ▼
  ┌────────────┐
  │ Production │ Deploy to live
  └────────────┘
```

---

## Summary

- CD deploys automatically after CI passes
- Vercel provides zero-config Next.js deployment
- AWS deployments use GitHub Actions with AWS credentials
- Environments separate staging from production
- Manual approval gates protect production
- Always have a rollback strategy

---

**Next:** [10.4 Docker Basics →](10-04-Docker-Basics)
