# 11.3 SSL Certificates with ACM

## Why SSL/HTTPS?

HTTPS encrypts traffic between the browser and server. Without it:
- Data can be intercepted (passwords, tokens)
- Browsers show "Not Secure" warning
- SEO ranking is penalized
- Modern APIs and features require HTTPS

---

## AWS Certificate Manager (ACM)

ACM provides **free** SSL certificates for AWS resources.

---

## Request a Certificate

1. AWS Console → Certificate Manager → Request certificate
2. Choose "Request a public certificate"
3. Add domain names:
   - `myapp.com`
   - `*.myapp.com` (wildcard — covers all subdomains)
4. Validation method: **DNS validation** (recommended)
5. Click "Request"

---

## Validate the Certificate

ACM needs to verify you own the domain:

1. After requesting, click the certificate
2. Click "Create records in Route 53" (one-click if domain is in Route 53)
3. AWS adds a CNAME record to your hosted zone
4. Wait 5-30 minutes for validation to complete
5. Status changes to "Issued"

---

## Using the Certificate

Attach to AWS resources:

| Resource | How to attach |
|----------|--------------|
| CloudFront | Distribution settings → Custom SSL certificate |
| ALB (Load Balancer) | Listener → HTTPS (443) → Select certificate |
| API Gateway | Custom domain → Choose certificate |

**Important:** For CloudFront, the certificate must be in `us-east-1` (regardless of your app's region).

---

## Summary

- ACM provides free SSL certificates
- Request for your domain + wildcard (`*.myapp.com`)
- DNS validation is easiest (one-click with Route 53)
- Attach to CloudFront, ALB, or API Gateway
- Certificates auto-renew

---

**Next:** [11.4 Static Hosting with S3 + CloudFront →](11-04-Static-Hosting-S3-CloudFront)
