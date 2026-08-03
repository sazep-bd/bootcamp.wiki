# 11.7 Container Hosting with Fargate

## What is Fargate?

**AWS Fargate** runs Docker containers without managing servers. You define your container, and Fargate handles the infrastructure.

> **Video:** [AWS ECS & Fargate Explained](https://www.youtube.com/watch?v=esISkPlnxL0) — TechWorld with Nana

> **Note:** Fargate is "serverless containers." You get the flexibility of Docker (any language, any runtime, any binary) with the convenience of serverless (no EC2 instances to patch, scale, or monitor). It's more expensive per-compute than EC2, but the operational savings often make up for it.

| | Lambda | Fargate |
|---|---|---|
| Runtime limit | 15 minutes | Unlimited |
| Startup time | Cold starts | Always running |
| Pricing | Per request | Per hour |
| Best for | APIs, event processing | Long-running services, WebSockets |

---

## Architecture

```
Internet → ALB (Load Balancer) → Fargate Tasks (your containers)
                                        ↓
                                  RDS (Database)
```

---

## Key Concepts

| Term | What it is |
|------|-----------|
| **ECS** | Elastic Container Service — orchestrates containers |
| **Cluster** | A group of services |
| **Service** | Keeps N copies of your task running |
| **Task Definition** | Blueprint for your container (image, CPU, memory, env vars) |
| **Task** | A running instance of a task definition |
| **ECR** | Elastic Container Registry — stores Docker images |

---

## Step 1: Push Image to ECR

```bash
# Create repository
aws ecr create-repository --repository-name blog-api

# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com

# Build and tag
docker build -t blog-api .
docker tag blog-api:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/blog-api:latest

# Push
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/blog-api:latest
```

---

## Step 2: Create Task Definition

```json
{
  "family": "blog-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "blog-api",
      "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/blog-api:latest",
      "portMappings": [{ "containerPort": 3000 }],
      "environment": [
        { "name": "NODE_ENV", "value": "production" },
        { "name": "PORT", "value": "3000" }
      ],
      "secrets": [
        { "name": "DATABASE_URL", "valueFrom": "arn:aws:ssm:...:parameter/blog/database-url" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/blog-api",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

---

## Step 3: Create Service with ALB

1. ECS → Clusters → Create Cluster (Fargate)
2. Create Service:
   - Launch type: Fargate
   - Task definition: `blog-api`
   - Desired tasks: 2 (for availability)
   - Load balancer: Create Application Load Balancer
   - Health check path: `/health`

---

## Step 4: Connect Domain

Route 53:
```
api.myapp.com   A   ALIAS → my-alb-1234.us-east-1.elb.amazonaws.com
```

---

## Deploying Updates

```bash
# Build new image
docker build -t blog-api .
docker tag blog-api:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/blog-api:latest
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/blog-api:latest

# Force new deployment
aws ecs update-service --cluster blog --service blog-api --force-new-deployment
```

ECS performs a rolling update — new tasks start before old ones stop (zero downtime).

---

## Summary

- Fargate runs containers without server management
- ECR stores Docker images (like Docker Hub, but private)
- ECS orchestrates services with desired task count
- ALB distributes traffic and provides health checks
- Rolling deployments for zero downtime
- Use for long-running services where Lambda doesn't fit

---

**Next:** [11.8 Infrastructure as Code with CDK →](11-08-Infrastructure-as-Code-with-CDK)
