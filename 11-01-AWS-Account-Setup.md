# 11.1 AWS Account Setup

## What is AWS?

**Amazon Web Services** (AWS) is the world's largest cloud platform. It provides servers, databases, storage, networking, and hundreds of other services — all rented on demand.

> **Video:** [AWS in 10 Minutes](https://www.youtube.com/watch?v=r4YIdn2eTm4) — Fireship

> **Video:** [AWS for Beginners — Full Course](https://www.youtube.com/watch?v=ulprqHHWlng) — freeCodeCamp

---

## Create an AWS Account

1. Go to https://aws.amazon.com → "Create an AWS Account"
2. Enter email, password, and account name
3. Add payment info (credit/debit card — you get 12 months of Free Tier)
4. Verify phone number
5. Select "Basic (Free)" support plan

---

## Set Up IAM (Security)

**Never use your root account for daily work.** Create an IAM user:

1. AWS Console → IAM → Users → Create User
2. Username: `admin`
3. Attach policy: `AdministratorAccess`
4. Enable console access (set a password)
5. Save the credentials

### Enable MFA (Multi-Factor Authentication)

1. IAM → Your user → Security credentials → MFA
2. Choose "Authenticator app"
3. Scan QR code with your phone (Google Authenticator, Authy)

---

## Install AWS CLI

```bash
# macOS
brew install awscli

# Or download from:
# https://aws.amazon.com/cli/
```

Configure:
```bash
aws configure
```

Enter:
- Access Key ID: (from IAM user)
- Secret Access Key: (from IAM user)
- Default region: `us-east-1`
- Output format: `json`

Verify:
```bash
aws sts get-caller-identity
```

---

## Set Up Billing Alerts

Avoid surprise charges:

1. AWS Console → Billing → Budgets → Create Budget
2. Choose "Zero spend budget" (alerts when you exceed Free Tier)
3. Add your email for notifications

---

## AWS Free Tier Highlights

| Service | Free Amount | Duration |
|---------|------------|----------|
| EC2 | 750 hrs/month (t2.micro) | 12 months |
| RDS | 750 hrs/month (db.t3.micro) | 12 months |
| S3 | 5 GB storage | 12 months |
| Lambda | 1M requests/month | Always free |
| CloudFront | 1 TB transfer/month | 12 months |
| DynamoDB | 25 GB storage | Always free |

---

## Summary

- AWS account created with billing alerts
- IAM admin user (never use root)
- MFA enabled for security
- AWS CLI installed and configured
- Understand Free Tier limits

---

**Next:** [11.2 Domain and DNS with Route 53 →](11-02-Domain-and-DNS-with-Route-53)
