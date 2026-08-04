# 12.12 Shell Scripting Basics

## Why Shell Scripting?

Developers write shell scripts for automation: CI/CD pipelines, deployment scripts, database backups, dev environment setup, and repetitive tasks.

> **Video:** [Bash Scripting Full Course for Beginners](https://www.youtube.com/watch?v=tK9Oc6AEnR4) — freeCodeCamp

> **Video:** [Shell Scripting Crash Course](https://www.youtube.com/watch?v=v-F3YLd6oMw) — Traversy Media

---

## Your First Script

**scripts/setup.sh:**

```bash
#!/bin/bash
# Setup script for new developers

echo "Setting up development environment..."

# Check Node.js
if ! command -v node &> /dev/null; then
    echo "❌ Node.js not installed. Install via nvm."
    exit 1
fi

echo "✓ Node.js $(node --version)"
echo "✓ npm $(npm --version)"

# Install dependencies
echo "Installing dependencies..."
npm ci

# Copy environment file
if [ ! -f .env ]; then
    cp .env.example .env
    echo "✓ Created .env from .env.example"
else
    echo "✓ .env already exists"
fi

# Run database migrations
echo "Running migrations..."
npx prisma migrate deploy

echo "✅ Setup complete! Run 'npm run dev' to start."
```

Make it executable:
```bash
chmod +x scripts/setup.sh
./scripts/setup.sh
```

---

## Essential Syntax

### Variables

```bash
NAME="Alice"
PORT=3000
CURRENT_DIR=$(pwd)
FILE_COUNT=$(ls | wc -l)

echo "Hello $NAME on port $PORT"
echo "Files: $FILE_COUNT"
```

### Conditionals

```bash
if [ -f ".env" ]; then
    echo "Environment file exists"
elif [ -f ".env.example" ]; then
    echo "Using example env"
    cp .env.example .env
else
    echo "No env file found!"
    exit 1
fi

# String comparison
if [ "$NODE_ENV" = "production" ]; then
    echo "Production mode"
fi

# Number comparison
if [ "$PORT" -gt 1024 ]; then
    echo "Port is valid"
fi
```

### Loops

```bash
# Loop over files
for file in src/*.ts; do
    echo "Processing $file"
done

# Loop over values
for env in dev staging prod; do
    echo "Deploying to $env..."
    STAGE=$env npx cdk deploy
done

# While loop
COUNT=0
while [ $COUNT -lt 5 ]; do
    echo "Attempt $COUNT"
    COUNT=$((COUNT + 1))
done
```

### Functions

```bash
deploy() {
    local stage=$1
    echo "Deploying to $stage..."
    STAGE=$stage npx cdk deploy --all --require-approval never
}

deploy "staging"
deploy "production"
```

---

## Common Patterns in Projects

### CI/CD Script

```bash
#!/bin/bash
set -euo pipefail  # Exit on error, undefined vars, pipe failures

echo "=== Running CI Pipeline ==="

echo "→ Installing..."
npm ci

echo "→ Linting..."
npm run lint

echo "→ Type checking..."
npm run typecheck

echo "→ Testing..."
npm test

echo "→ Building..."
npm run build

echo "✅ All checks passed!"
```

### Database Backup

```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_${TIMESTAMP}.sql"

pg_dump "$DATABASE_URL" > "backups/$BACKUP_FILE"
echo "Backup created: $BACKUP_FILE"

# Delete backups older than 7 days
find backups/ -name "*.sql" -mtime +7 -delete
```

### Wait for Service

```bash
#!/bin/bash
# Wait for database to be ready before starting app

echo "Waiting for PostgreSQL..."
until pg_isready -h localhost -p 5432 -q; do
    echo "  ...not ready, retrying in 2s"
    sleep 2
done

echo "✓ PostgreSQL is ready"
npm run start
```

---

## Useful One-Liners

```bash
# Find and kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Count lines of code (excluding node_modules)
find src -name "*.ts" | xargs wc -l

# Find large files in git history
git rev-list --objects --all | git cat-file --batch-check='%(objectsize) %(rest)' | sort -rn | head -20

# Watch a file for changes
watch -n 2 "curl -s http://localhost:3000/health | jq ."

# Replace text in all files
grep -rl "oldText" src/ | xargs sed -i '' 's/oldText/newText/g'

# Check if port is available
nc -z localhost 3000 && echo "in use" || echo "available"
```

---

## set -euo pipefail (Always Use This)

```bash
#!/bin/bash
set -euo pipefail

# -e: Exit immediately if a command fails
# -u: Treat unset variables as errors
# -o pipefail: Pipe fails if any command in it fails
```

Without this, scripts continue after errors — hiding bugs.

---

## Summary

- Shell scripts automate repetitive tasks (setup, deploy, CI)
- `#!/bin/bash` + `chmod +x` makes a file executable
- `set -euo pipefail` at the top catches errors immediately
- Variables, conditionals, loops, and functions work like any language
- Common in: CI/CD pipelines, Docker entrypoints, deploy scripts
- Every developer reads/writes these — not optional

---

**Back to:** [Home](Home)
