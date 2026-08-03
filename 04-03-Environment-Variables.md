# 4.3 Environment Variables

## What are Environment Variables?

Environment variables are values stored outside your code that configure how your application runs. They're used for:

- API keys and secrets
- Database connection strings
- Port numbers
- Feature flags
- Anything that changes between environments (dev, staging, production)

> **Video:** [Environment Variables Explained](https://www.youtube.com/watch?v=GlBTEjhKAXs) — CodeWithHarry

> **Note:** Environment variables exist at the operating system level — they're not a JavaScript concept. Every programming language can read them. The `.env` file pattern with `dotenv` is a Node.js convenience that loads variables from a file into `process.env` so you don't have to set them in your terminal each time.

**Why not hardcode them?**
- Security: Secrets stay out of your code (and Git)
- Flexibility: Same code works in different environments
- Best practice: The industry standard approach

---

## .env Files

The convention is to store environment variables in a `.env` file:

```bash
touch .env
```

```env
# .env
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
JWT_SECRET=my-super-secret-key-change-in-production
API_KEY=sk-abc123def456
NODE_ENV=development
```

**Rules:**
- No spaces around `=`
- No quotes needed (unless value has spaces)
- Comments start with `#`
- One variable per line

---

## Loading with dotenv

Install the `dotenv` package:

```bash
npm install dotenv
```

### Option 1: Import in code

```javascript
// Load at the very top of your entry file
import "dotenv/config";

// Now environment variables are available
console.log(process.env.PORT);         // "3000"
console.log(process.env.DATABASE_URL); // "postgresql://..."
console.log(process.env.JWT_SECRET);   // "my-super-secret..."
```

### Option 2: Use Node.js built-in (Node 20.6+)

```bash
node --env-file=.env src/index.js
```

```json
{
  "scripts": {
    "dev": "node --env-file=.env --watch src/index.js"
  }
}
```

No package needed!

---

## Never Commit .env

Add to `.gitignore`:

```
.env
.env.local
.env.production
```

Instead, create a `.env.example` file that shows what variables are needed (without real values):

```env
# .env.example (commit this — shows structure without secrets)
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
JWT_SECRET=change-me-to-a-real-secret
API_KEY=your-api-key-here
NODE_ENV=development
```

When someone clones your project, they copy `.env.example` to `.env` and fill in their values.

---

## Accessing Environment Variables

```javascript
import "dotenv/config";

const config = {
    port: parseInt(process.env.PORT || "3000"),
    databaseUrl: process.env.DATABASE_URL,
    jwtSecret: process.env.JWT_SECRET,
    nodeEnv: process.env.NODE_ENV || "development",
    isDev: process.env.NODE_ENV !== "production",
};

// Validate required variables
const required = ["DATABASE_URL", "JWT_SECRET"];
for (const key of required) {
    if (!process.env[key]) {
        console.error(`Missing required environment variable: ${key}`);
        process.exit(1);
    }
}

export default config;
```

---

## Different Environments

You might have different `.env` files:

```
.env              → Default/development
.env.local        → Your personal overrides (gitignored)
.env.test         → Test environment
.env.production   → Production values (often not a file — set on the server)
```

### In Production (AWS, Vercel, etc.)

You don't use `.env` files in production. Instead:
- Set variables in the hosting platform's dashboard
- Use AWS Secrets Manager / Parameter Store
- Use CI/CD pipeline secrets (GitHub Actions)

---

## Validation with Zod

For robust apps, validate your environment at startup:

```bash
npm install zod
```

```javascript
import "dotenv/config";
import { z } from "zod";

const envSchema = z.object({
    PORT: z.string().default("3000"),
    DATABASE_URL: z.string().url(),
    JWT_SECRET: z.string().min(10),
    NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
});

const env = envSchema.parse(process.env);

export default env;
// Now env.PORT is guaranteed to exist and be valid
```

If validation fails, the app crashes immediately with a clear error — much better than crashing later with a cryptic message.

---

## Practice Exercise

1. Create a new project with a `.env` file containing:
   ```env
   APP_NAME=My Cool App
   PORT=4000
   SECRET_KEY=my-secret-123
   DEBUG=true
   ```

2. Create `config.js` that loads and exports these variables

3. Create `index.js` that imports config and prints:
   ```
   🚀 My Cool App starting on port 4000
   🔧 Debug mode: enabled
   ```

4. Create a `.env.example` with placeholder values

5. Verify `.env` is in `.gitignore`

---

## Summary

- Environment variables configure your app without hardcoding values
- Store them in `.env` files (never commit these!)
- Load with `dotenv/config` or Node 20.6+ `--env-file`
- Provide `.env.example` for other developers
- Validate required variables at startup
- In production, set variables on the hosting platform

---

**Next:** [4.4 Project: CLI Task Manager →](04-04-Project-CLI-Task-Manager)
