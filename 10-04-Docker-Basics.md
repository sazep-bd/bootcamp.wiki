# 10.4 Docker Basics

## What is Docker?

**Docker** packages your application and all its dependencies into a **container** — a lightweight, portable unit that runs the same everywhere (your laptop, CI, AWS).

**Problem Docker solves:** "Works on my machine" — Docker guarantees your app runs identically in every environment.

> **Video:** [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ) — Fireship

> **Video:** [Docker Tutorial for Beginners — Full Course](https://www.youtube.com/watch?v=fqMOX6JJhGo) — freeCodeCamp

> **Note:** Docker is NOT a virtual machine. VMs emulate an entire operating system (heavy, slow to start). Containers share the host OS kernel and only package the app + its dependencies (lightweight, starts in seconds). Think of VMs as separate houses and containers as apartments in the same building.

---

## Install Docker

- **macOS/Windows:** Install Docker Desktop from https://docker.com
- **Linux:** `sudo apt install docker.io`

Verify: `docker --version`

---

## Core Concepts

| Concept | Analogy |
|---------|---------|
| **Image** | A recipe/blueprint |
| **Container** | A running instance of an image |
| **Dockerfile** | Instructions to build an image |
| **Registry** | An image store (Docker Hub, ECR) |

---

## Dockerfile for a Node.js API

**Dockerfile:**

```dockerfile
# Use official Node.js image as base
FROM node:20-alpine

# Set working directory inside container
WORKDIR /app

# Copy dependency files first (for better caching)
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY src/ ./src/
COPY prisma/ ./prisma/

# Generate Prisma client
RUN npx prisma generate

# Expose the port
EXPOSE 3000

# Start the application
CMD ["node", "src/index.js"]
```

**.dockerignore:**

```
node_modules
.git
.env
coverage
dist
*.md
```

---

## Build and Run

```bash
# Build the image
docker build -t my-api .

# Run a container
docker run -p 3000:3000 --env-file .env my-api

# Run in background (detached)
docker run -d -p 3000:3000 --name my-api-container my-api

# View running containers
docker ps

# View logs
docker logs my-api-container

# Stop container
docker stop my-api-container

# Remove container
docker rm my-api-container
```

---

## Docker Compose (Multi-Container)

Run your app + database together:

**docker-compose.yml:**

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/blog
      JWT_SECRET: dev-secret
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: blog
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

```bash
# Start everything
docker compose up

# Start in background
docker compose up -d

# Stop everything
docker compose down

# Rebuild after code changes
docker compose up --build
```

---

## Multi-Stage Build (Smaller Images)

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (smaller image)
FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker build -t name .` | Build image |
| `docker run -p 3000:3000 name` | Run container |
| `docker ps` | List running containers |
| `docker logs container-name` | View logs |
| `docker stop container-name` | Stop container |
| `docker compose up` | Start multi-container app |
| `docker compose down` | Stop and remove containers |

---

## Section 10 Checklist ✅

- [ ] GitHub Actions workflows configured
- [ ] CI pipeline: lint, test, build
- [ ] CD pipeline: auto-deploy on merge
- [ ] Docker containerization basics
- [ ] docker-compose for local development

---

**Next:** [11.1 AWS Account Setup →](11-01-AWS-Account-Setup)
