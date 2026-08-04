# 15.1 AWS Developer Overview

## Why AWS?

AWS holds ~32% of the cloud market — more than Azure and GCP combined. Most startups and enterprises run on AWS. Cloud skills are the highest-paid specialization in software engineering.

> **Video:** [AWS Certified Developer Associate — Full Course](https://www.youtube.com/watch?v=RrKRN9zRBWs) — freeCodeCamp

> **Video:** [AWS Services Explained in 10 Minutes](https://www.youtube.com/watch?v=r4YIdn2eTm4) — Fireship

---

## Career Path

| Level | Role | Salary (US) |
|-------|------|-------------|
| Entry | Cloud Developer / Junior DevOps | $80-100k |
| Mid | AWS Developer / Cloud Engineer | $120-150k |
| Senior | Senior Cloud Architect | $160-200k |
| Lead | Principal Engineer / CTO | $200k+ |

### AWS Certifications (Optional but Valuable)

| Cert | Level | Focus |
|------|-------|-------|
| **Cloud Practitioner** | Foundational | General AWS knowledge |
| **Developer Associate** | Associate | Building on AWS (this track aligns closely) |
| **Solutions Architect Associate** | Associate | Designing systems |
| **DevOps Engineer Professional** | Professional | CI/CD + infrastructure |

This track prepares you for the **Developer Associate** exam naturally.

---

## Services Covered in This Track

```
┌─────────────────────────────────────────────────────────┐
│                    Your Application                       │
├─────────────────────────────────────────────────────────┤
│  Compute     │  Lambda, Fargate                         │
│  API         │  API Gateway (REST + HTTP)                │
│  Database    │  DynamoDB, RDS                           │
│  Storage     │  S3, CloudFront                          │
│  Messaging   │  EventBridge, SQS, SNS                   │
│  Workflow    │  Step Functions                           │
│  IaC         │  CDK (TypeScript)                        │
│  CI/CD       │  GitHub Actions + CodePipeline            │
│  Observ.     │  CloudWatch, X-Ray                       │
│  Security    │  IAM, Secrets Manager, KMS               │
└─────────────────────────────────────────────────────────┘
```

---

## AWS Account Setup

If you haven't already (from Track 1, Section 11.1):

1. Create account at https://aws.amazon.com
2. Create an IAM user with `AdministratorAccess`
3. Enable MFA on root AND IAM user
4. Set up billing alerts ($0 budget)
5. Install AWS CLI: `brew install awscli`
6. Configure: `aws configure` (Access Key, Secret Key, region `us-east-1`)

Verify:
```bash
aws sts get-caller-identity
```

> **Note:** Everything in this track uses **Free Tier** where possible. Lambda gives you 1M free requests/month, DynamoDB gives 25GB free, S3 gives 5GB free. You can complete this entire track without spending money if you're careful.

---

## The AWS Development Loop

```
Write code (TypeScript)
    ↓
Define infrastructure (CDK)
    ↓
Deploy (cdk deploy)
    ↓
Test (invoke Lambda, call API)
    ↓
Monitor (CloudWatch logs)
    ↓
Iterate
```

Unlike traditional development where you run everything locally, AWS development deploys to the cloud early and often. CDK makes this fast (minutes, not hours).

---

## Prerequisites Check

Before starting Section 16, you MUST have completed:

- [x] **Section 1** (1.1–1.5): Terminal, Node.js, VS Code, Git
- [x] **Section 3** (3.1–3.6): JavaScript fundamentals, async/await
- [x] **Section 4** (4.1–4.3): Node.js modules, npm, environment variables
- [x] **Section 9.5**: TypeScript basics (CDK is TypeScript)
- [x] **Section 10.4**: Docker basics (needed for Fargate)

```bash
node --version     # v18+ or v20+
npm --version      # any
aws --version      # aws-cli/2.x
git --version      # any
code --version     # VS Code
```

---

## Summary

- AWS is the dominant cloud platform — high demand, high pay
- This track covers serverless, IaC, event-driven, and observability
- Aligns with AWS Developer Associate certification
- Everything uses Free Tier — no cost to learn
- CDK (TypeScript) is the infrastructure tool throughout

---

**Next:** [16.2 AWS CLI and SDK →](15-02-AWS-CLI-and-SDK)
