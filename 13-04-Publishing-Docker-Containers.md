# 13.4 Publishing Docker Containers

## Why Publish Docker Images?

Publishing Docker images to a registry lets you:
- Deploy the same image to any environment (staging, production)
- Share images with your team
- Use CI/CD to build and deploy automatically
- Version your deployments (roll back to a previous image)

> **Video:** [Publish Docker Images — Docker Hub & GitHub Registry](https://www.youtube.com/watch?v=iqqDU2crIEQ) — TechWorld with Nana

> **Video:** [Docker Push & Pull Explained](https://www.youtube.com/watch?v=76fBBENOxkQ) — TechWorld with Nana

---

## Container Registries

A registry stores and distributes Docker images (like npm for packages):

| Registry | Cost | Setup | Best for |
|----------|------|-------|----------|
| **Docker Hub** | Free (public repos) | Easiest — just sign up | Learning, open source, personal projects |
| **GitHub Container Registry (ghcr.io)** | Free (public repos) | Easy — uses your GitHub account | GitHub-integrated projects, teams |
| **Amazon ECR** | Paid (per GB stored) | Complex (AWS account, IAM) | Production AWS deployments |

**We'll focus on Docker Hub and ghcr.io** — both are free, easy to set up, and what most developers use day-to-day. ECR is covered in [Section 11.7](11-07-Container-Hosting-with-Fargate) for AWS production deployments.

---

## Publishing to Docker Hub (Recommended Starting Point)

### Step 1: Create a Free Account

Sign up at https://hub.docker.com (free plan gives unlimited public repositories).

### Step 2: Login from Terminal

```bash
docker login
# Enter your Docker Hub username and password
```

> **Note:** For CI/CD, create an Access Token instead of using your password:
>
> **How to create a Docker Hub Access Token:**
> 1. Log in at https://hub.docker.com
> 2. Click your avatar (top-right) → **Account Settings**
> 3. Click **Security** in the left sidebar
> 4. Click **New Access Token**
> 5. Description: "GitHub Actions" (or something descriptive)
> 6. Permissions: **Read & Write**
> 7. Click **Generate**
> 8. **Copy the token immediately** (you won't see it again)
> 9. Add it as `DOCKERHUB_TOKEN` in your GitHub repo secrets ([how to add secrets](10-01-GitHub-Actions-Basics))
> 10. Add your Docker Hub username as `DOCKERHUB_USERNAME` in secrets too

### Step 3: Build Your Image

```bash
docker build -t blog-api .
```

### Step 4: Tag with Your Username

Docker Hub images follow the format: `username/image-name:tag`

```bash
# Tag with version
docker tag blog-api yourusername/blog-api:1.0.0

# Tag with latest (convenience pointer)
docker tag blog-api yourusername/blog-api:latest
```

> **Note:** Always tag with a specific version AND `latest`. The version tag is immutable (safe for rollbacks). The `latest` tag is a moving pointer to the newest version. In production, always deploy by version — never `latest`.

### Step 5: Push

```bash
docker push yourusername/blog-api:1.0.0
docker push yourusername/blog-api:latest
```

Your image is now live at: `https://hub.docker.com/r/yourusername/blog-api`

Anyone in the world can pull it:
```bash
docker pull yourusername/blog-api:1.0.0
docker run -p 3000:3000 yourusername/blog-api:1.0.0
```

### Complete Workflow

```bash
# Build → Tag → Push (all together)
docker build -t yourusername/blog-api:1.1.0 .
docker push yourusername/blog-api:1.1.0
docker tag yourusername/blog-api:1.1.0 yourusername/blog-api:latest
docker push yourusername/blog-api:latest
```

---

## Publishing to GitHub Container Registry (ghcr.io)

**ghcr.io** is tightly integrated with GitHub — images live alongside your code. Great for team projects.

### Step 1: Create a Personal Access Token

GitHub → Settings → Developer settings → Personal access tokens (classic) → Generate

Select scopes:
- `write:packages`
- `read:packages`

Save the token.

### Step 2: Login

```bash
export CR_PAT=your_token_here
echo $CR_PAT | docker login ghcr.io -u yourusername --password-stdin
```

### Step 3: Build, Tag, and Push

```bash
docker build -t blog-api .
docker tag blog-api ghcr.io/yourusername/blog-api:1.0.0
docker tag blog-api ghcr.io/yourusername/blog-api:latest
docker push ghcr.io/yourusername/blog-api:1.0.0
docker push ghcr.io/yourusername/blog-api:latest
```

### Step 4: Make It Public (optional)

By default, ghcr.io packages are private. To make them public:

GitHub → Your Profile → Packages → Click the package → Package settings → Change visibility → Public

### Advantage of ghcr.io

In GitHub Actions, authentication is automatic with `GITHUB_TOKEN` — no extra secrets needed:

```yaml
- name: Login to ghcr.io
  uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

---

## Automating with GitHub Actions

### Publish to Docker Hub on Version Tag

**.github/workflows/docker-publish.yml:**

```yaml
name: Publish Docker Image

on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Extract version from tag
        id: version
        run: echo "VERSION=${GITHUB_REF_NAME#v}" >> $GITHUB_OUTPUT

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/blog-api:${{ steps.version.outputs.VERSION }}
            ${{ secrets.DOCKERHUB_USERNAME }}/blog-api:latest
```

**Workflow:**
1. Create a git tag: `git tag v1.2.0 && git push --tags`
2. GitHub Actions automatically builds and pushes to Docker Hub
3. Image available at `yourusername/blog-api:1.2.0`

### Publish to ghcr.io on Merge to Main

```yaml
name: Publish to GitHub Registry

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to ghcr.io
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
```

> **Note:** With ghcr.io, you don't need to create any extra secrets — `GITHUB_TOKEN` is provided automatically. This makes ghcr.io the easiest registry for CI/CD.

---

## Image Tagging Strategy

| Tag | Purpose | Example |
|-----|---------|---------|
| `latest` | Most recent build | `blog-api:latest` |
| Version | Specific release | `blog-api:1.2.3` |
| Git SHA | Exact commit (CI) | `blog-api:a1b2c3d` |
| Branch | Feature testing | `blog-api:feature-auth` |

**Best practice for production:** Deploy by version tag or git SHA. Never deploy `latest` — it's ambiguous and makes rollbacks unclear.

---

## Image Size Optimization

Smaller images = faster pulls = faster deployments:

```dockerfile
# Bad: ~1.2 GB (full Node.js image + all deps)
FROM node:20
COPY . .
RUN npm install
CMD ["node", "src/index.js"]

# Good: ~150 MB (Alpine + multi-stage)
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Check your image size:
```bash
docker images blog-api
```

---

## Security Scanning

Scan images for known vulnerabilities before deploying:

```bash
# Docker Scout (built into Docker Desktop)
docker scout cves yourusername/blog-api:latest

# Trivy (open source, most popular)
trivy image yourusername/blog-api:latest
```

Add to CI:
```yaml
- name: Scan for vulnerabilities
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: yourusername/blog-api:latest
    severity: HIGH,CRITICAL
    exit-code: 1  # Fail the build if vulnerabilities found
```

---

## Exercise: Publish Your First Image

1. Make sure Docker is running (`docker --version`)
2. Create a Docker Hub account at https://hub.docker.com
3. Login: `docker login`
4. Build your blog-api (from Section 10): `docker build -t yourusername/blog-api:1.0.0 .`
5. Push: `docker push yourusername/blog-api:1.0.0`
6. Visit your Docker Hub page — verify the image is there
7. On a different machine (or delete local image), pull and run:
   ```bash
   docker pull yourusername/blog-api:1.0.0
   docker run -p 3000:3000 yourusername/blog-api:1.0.0
   ```
8. **Bonus:** Set up the GitHub Actions workflow to auto-publish on tags

---

## When You Need a Private Registry

For production workloads where images should not be public:

- **Docker Hub** — paid plan for private repos ($5/month)
- **ghcr.io** — private by default (free for GitHub users)
- **AWS ECR** — see [Section 11.7](11-07-Container-Hosting-with-Fargate) (requires AWS account and IAM setup)

For learning and open-source projects, Docker Hub and ghcr.io (public) are all you need.

---

## Summary

- **Docker Hub** is the easiest starting point (free, sign up + push)
- **ghcr.io** is best for GitHub-based projects (zero extra secrets in CI)
- Tag images with version + latest; deploy by version in production
- Automate with GitHub Actions (build on tag or merge)
- Multi-stage builds reduce image size dramatically
- Always scan for vulnerabilities before deploying
- ECR is for production AWS — don't start there for learning

---

## Section 13 Checklist ✅

- [ ] Understand SemVer and version ranges
- [ ] Set up semantic-release for automated versioning
- [ ] Can publish an npm package manually and via CI
- [ ] Can publish Docker images to Docker Hub and ghcr.io
- [ ] Automated image builds with GitHub Actions
- [ ] Image optimization and security scanning

---

**You've completed the Full Stack Developer Bootcamp!** Go back to the [Home](Home) page to review your progress.
