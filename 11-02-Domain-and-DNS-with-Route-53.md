# 11.2 Domain and DNS with Route 53

## What is DNS?

**DNS** (Domain Name System) translates human-readable domain names into IP addresses:
```
myapp.com → 52.84.123.45
```

> **Video:** [DNS Explained in 100 Seconds](https://www.youtube.com/watch?v=UVR9lhUGAyU) — Fireship

> **Video:** [AWS Route 53 — Domain Registration & DNS](https://www.youtube.com/watch?v=BtiS0QyiTK8) — Be A Better Dev

---

## What is Route 53?

**Route 53** is AWS's DNS service. It lets you buy domains and manage DNS records.

---

## Buy a Domain

1. AWS Console → Route 53 → Registered Domains → Register Domain
2. Search for your desired domain (e.g., `mybootcampapp.com`)
3. Add to cart and complete purchase ($10-15/year for `.com`)
4. Route 53 automatically creates a **Hosted Zone**

---

## DNS Records

| Record Type | Purpose | Example |
|-------------|---------|---------|
| **A** | Points domain to an IPv4 address | `myapp.com → 52.84.123.45` |
| **AAAA** | Points to IPv6 address | |
| **CNAME** | Points domain to another domain | `www.myapp.com → myapp.com` |
| **ALIAS** | Points to AWS resource (CloudFront, ALB) | `myapp.com → d1234.cloudfront.net` |
| **MX** | Email routing | |
| **TXT** | Verification, SPF records | |

---

## Common DNS Setup

### Point domain to CloudFront (static site)

```
myapp.com       A     ALIAS → d1234.cloudfront.net
www.myapp.com   CNAME       → myapp.com
```

### Point subdomain to an API (ALB)

```
api.myapp.com   A     ALIAS → my-alb-1234.us-east-1.elb.amazonaws.com
```

---

## Adding Records

1. Route 53 → Hosted Zones → Click your domain
2. Click "Create Record"
3. Choose record type, enter value
4. TTL: 300 (5 minutes) for testing, 3600+ for production

---

## Summary

- Route 53 manages domains and DNS
- Buy domains directly in AWS
- A/ALIAS records point to IP addresses or AWS resources
- CNAME points one domain to another
- DNS changes propagate in minutes to hours

---

**Next:** [11.3 SSL Certificates with ACM →](11-03-SSL-Certificates-with-ACM)
