# 16.11 CI/CD on AWS

## Deploying CDK from CI

Your CDK infrastructure deploys from GitHub Actions — never from your laptop in production.

> **Video:** [CI/CD for AWS CDK](https://www.youtube.com/watch?v=bnGZoalPNEg) — Be A Better Dev

---

## GitHub Actions + CDK Deploy

**.github/workflows/deploy.yml:**

```yaml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci
      - run: npm test

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
          aws-region: us-east-1

      - name: CDK Deploy
        run: npx cdk deploy --all --require-approval never
        env:
          STAGE: prod
```

### OIDC (No Access Keys!)

Instead of storing AWS access keys in GitHub secrets, use OIDC federation — GitHub proves its identity to AWS directly. More secure, no credentials to rotate.

Setup: Create an IAM role that trusts GitHub's OIDC provider.

---

## Multi-Environment Pipeline

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: npx cdk deploy --all
        env:
          STAGE: staging

  integration-tests:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - run: npm run test:integration
        env:
          API_URL: https://staging-api.myapp.com

  deploy-production:
    needs: integration-tests
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: npx cdk deploy --all
        env:
          STAGE: prod
```

Flow: Push → Deploy staging → Run tests → Deploy production

---

## Blue-Green with Lambda Aliases

```typescript
// CDK: weighted alias for gradual rollout
const alias = fn.addAlias("live");
new codedeploy.LambdaDeploymentGroup(this, "DeployGroup", {
  alias,
  deploymentConfig: codedeploy.LambdaDeploymentConfig.LINEAR_10PERCENT_EVERY_1MINUTE,
  alarms: [errorAlarm], // Auto-rollback if alarm fires
});
```

Traffic shifts gradually: 10% → 20% → ... → 100%. If errors spike, rolls back automatically.

---

## Summary

- Deploy CDK from CI (never manually in production)
- OIDC federation replaces access keys (more secure)
- Multi-environment: staging → test → production
- Blue-green deployments with Lambda aliases
- Auto-rollback on CloudWatch alarms

---

**Next:** [16.12 Observability →](16-12-Observability)
