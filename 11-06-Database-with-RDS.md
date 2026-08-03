# 11.6 Database with RDS

## What is RDS?

**RDS** (Relational Database Service) is a managed database. AWS handles backups, patching, replication, and failover — you just use the database.

Supports: PostgreSQL, MySQL, MariaDB, Oracle, SQL Server.

---

## Create a PostgreSQL Instance

1. AWS Console → RDS → Create Database
2. Engine: **PostgreSQL**
3. Template: **Free tier**
4. Instance: `db.t3.micro` (free tier eligible)
5. Storage: 20 GB (free tier)
6. DB instance identifier: `blog-api-db`
7. Master username: `postgres`
8. Master password: (set a strong password)
9. Connectivity:
   - VPC: Default
   - Public access: **Yes** (for development only — **No** in production)
   - Security group: Create new
10. Create database (takes 5-10 minutes)

---

## Connect from Your App

Once created, find the endpoint in RDS → Databases → your instance:

```
blog-api-db.abc123.us-east-1.rds.amazonaws.com
```

Your DATABASE_URL:
```env
DATABASE_URL="postgresql://postgres:yourpassword@blog-api-db.abc123.us-east-1.rds.amazonaws.com:5432/blog"
```

---

## Security Groups

Control who can access your database:

1. EC2 → Security Groups → Find your RDS security group
2. Inbound rules → Edit
3. For development: Allow PostgreSQL (5432) from your IP
4. For production: Allow only from your Lambda/Fargate security group

**Production rule:** Database should NEVER be publicly accessible. Only your app's security group can reach it.

---

## Run Migrations

```bash
# Set the production DATABASE_URL
export DATABASE_URL="postgresql://postgres:pass@your-rds-endpoint:5432/blog"

# Run Prisma migrations
npx prisma migrate deploy
```

---

## Backups

RDS automatically takes daily backups (7-day retention by default). You can also create manual snapshots:

```bash
aws rds create-db-snapshot \
  --db-instance-identifier blog-api-db \
  --db-snapshot-identifier blog-api-backup-2025-01-15
```

---

## Summary

- RDS provides managed PostgreSQL (backups, patches, scaling)
- Free tier: `db.t3.micro` with 20 GB for 12 months
- Never expose production databases publicly
- Use security groups to restrict access
- Run migrations with `prisma migrate deploy`

---

**Next:** [11.7 Container Hosting with Fargate →](11-07-Container-Hosting-with-Fargate)
