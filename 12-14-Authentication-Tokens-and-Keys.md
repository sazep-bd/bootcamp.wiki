# 12.14 Authentication: Tokens, Keys, and Credentials

## Why This Topic?

Developers constantly authenticate with services — GitHub, npm, Docker Hub, AWS, CI/CD systems, APIs. Each uses a different mechanism. Understanding the authentication landscape prevents locked-out deploys, security incidents, and "it works on my machine" problems.

> **Video:** [SSH Keys, PATs, and Deploy Keys Explained](https://www.youtube.com/watch?v=WgZIv5HI44o) — Fireship

> **Video:** [GitHub Authentication — All Methods Explained](https://www.youtube.com/watch?v=Z3ELWci34cM) — Cameron McKenzie

---

## Authentication Methods Overview

| Method | What It Is | Where It's Used |
|--------|-----------|----------------|
| **SSH Key** | Cryptographic key pair (public + private) | Git push/pull, server access |
| **Personal Access Token (PAT)** | Long-lived API token | GitHub API, npm, Docker Hub, CI |
| **Deploy Key** | SSH key scoped to one repo | CI/CD, read-only server access |
| **GitHub App Token** | Short-lived, scoped, renewable | Enterprise CI/CD, automations |
| **OAuth Token** | Delegated access (user grants permission) | Third-party app integrations |
| **OIDC (OpenID Connect)** | Federated identity (no stored secrets) | GitHub Actions → AWS/GCP/Azure |
| **API Key** | Simple string token | Third-party APIs (Stripe, Twilio) |
| **Service Account** | Machine identity (no human) | Cloud services, CI/CD |

---

## SSH Keys (Deep Dive)

Section 1.4 covered basic SSH setup. Here's the professional level.

### Multiple SSH Keys (Multiple Accounts/Services)

You might have: personal GitHub, work GitHub, GitLab, Bitbucket, servers.

**~/.ssh/config:**

```
# Personal GitHub
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

# Work GitHub
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work

# GitLab
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519_gitlab

# Production server
Host prod-server
    HostName 52.14.123.45
    User deploy
    IdentityFile ~/.ssh/id_ed25519_deploy
    Port 22
```

**Usage:**

```bash
# Clone with personal key
git clone git@github-personal:myuser/my-repo.git

# Clone with work key
git clone git@github-work:company/company-repo.git
```

### Generate Keys for Each Purpose

```bash
# Personal
ssh-keygen -t ed25519 -C "personal@email.com" -f ~/.ssh/id_ed25519_personal

# Work
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work

# Deploy (no passphrase for CI)
ssh-keygen -t ed25519 -C "deploy-key" -f ~/.ssh/id_ed25519_deploy -N ""
```

### Deploy Keys (Read-Only Repo Access)

Deploy keys are SSH keys scoped to a single repository. Used for:
- CI/CD systems that need to pull code
- Servers that need to pull updates
- Limited access (no push by default)

**Setup:**

1. Generate a key: `ssh-keygen -t ed25519 -f ~/.ssh/deploy_myapp -N ""`
2. GitHub → Repo → Settings → Deploy Keys → Add key
3. Paste the `.pub` file content
4. Check "Allow write access" only if the service needs to push

---

## Personal Access Tokens (PATs)

PATs replace passwords for API access. GitHub removed password authentication in 2021 — PATs are required.

### GitHub PAT

**Create:**

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** (recommended)
2. Token name: descriptive (e.g., "CI npm publish")
3. Expiration: 30/60/90 days (never "No expiration" in production)
4. Repository access: select specific repos (least privilege)
5. Permissions: only what's needed

**Types:**

| Type | Scope | Use Case |
|------|-------|----------|
| Fine-grained (new) | Per-repo, specific permissions | CI/CD, automations |
| Classic | Broad scopes | Legacy, quick scripts |

**Using a PAT:**

```bash
# Git operations (instead of SSH)
git clone https://YOUR-TOKEN@github.com/user/repo.git

# API calls
curl -H "Authorization: Bearer YOUR-TOKEN" https://api.github.com/user

# In CI (stored as secret)
env:
  GITHUB_TOKEN: ${{ secrets.MY_PAT }}
```

### npm Token

For publishing packages from CI:

1. npmjs.com → Access Tokens → Generate New Token
2. Type: **Automation** (read + publish, no 2FA prompt)
3. Copy the token
4. Add as GitHub secret: `NPM_TOKEN`

**Usage in CI:**

```yaml
- run: npm publish
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**In `.npmrc` (local):**

```
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

### Docker Hub Token

1. Docker Hub → Account Settings → Security → New Access Token
2. Description: "GitHub Actions"
3. Permissions: Read & Write
4. Copy token

**Usage:**

```bash
# CLI login
echo $DOCKER_TOKEN | docker login -u username --password-stdin

# CI
- uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}
```

---

## GitHub App Tokens (Enterprise/Advanced)

For organizations that need:
- Tokens that aren't tied to a person (employee leaves → token still works)
- Fine-grained permissions per installation
- Auto-renewable short-lived tokens
- Audit trails

```yaml
# In GitHub Actions — use a GitHub App instead of PAT
- name: Generate token
  id: app-token
  uses: actions/create-github-app-token@v1
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}

- name: Use the token
  run: |
    git push
  env:
    GITHUB_TOKEN: ${{ steps.app-token.outputs.token }}
```

---

## OIDC (No Stored Secrets)

The most secure method for CI → Cloud authentication. No secrets stored at all — GitHub proves its identity directly to AWS/GCP/Azure.

### GitHub Actions → AWS (OIDC)

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS (no access keys!)
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
      aws-region: us-east-1
```

**How it works:**
1. GitHub generates a short-lived JWT proving "this is repo X, workflow Y"
2. AWS verifies the JWT against GitHub's OIDC provider
3. AWS issues temporary credentials (15 min)
4. No long-lived secrets exist anywhere

> **Note:** OIDC is the gold standard for CI → Cloud auth. If you see `AWS_ACCESS_KEY_ID` in GitHub secrets, that's the old way. OIDC is more secure (no credentials to rotate/leak).

---

## Token Security Best Practices

### Storage

| Environment | Store Tokens In |
|-------------|----------------|
| Local dev | `~/.ssh/`, `~/.npmrc`, `~/.docker/config.json` |
| CI/CD | GitHub Secrets, environment variables |
| Production | AWS Secrets Manager, HashiCorp Vault |
| Never | Source code, `.env` committed to git, Slack messages |

### Rotation

| Token Type | Rotation Schedule |
|-----------|-------------------|
| SSH keys | Yearly or when compromised |
| PATs | 30-90 day expiry (forced by creation) |
| npm tokens | On employee departure |
| AWS keys | Use OIDC instead (no rotation needed) |
| API keys | Per service recommendation |

### If a Token is Leaked

```bash
# 1. Revoke immediately
#    GitHub: Settings → Tokens → Delete
#    npm: Access Tokens → Delete
#    AWS: IAM → Deactivate key

# 2. Check for damage
#    GitHub: Security log (Settings → Security → Audit log)
#    AWS: CloudTrail events
#    npm: Check for unauthorized publishes

# 3. Generate new token

# 4. Update all systems using the old token

# 5. Add to .gitignore / gitleaks config to prevent recurrence
```

### Preventing Leaks

```bash
# Gitleaks (pre-commit hook)
echo "npx gitleaks git --staged --verbose" >> .husky/pre-commit

# .gitignore (always include)
.env
.env.local
*.pem
*.key
.npmrc
```

---

## Common Patterns by Service

| Service | Auth Method | Where to Get |
|---------|-------------|-------------|
| GitHub (push/pull) | SSH key | Settings → SSH keys |
| GitHub API | Fine-grained PAT | Settings → Developer settings |
| GitHub Actions | `GITHUB_TOKEN` (auto) | Automatic (no setup) |
| GitHub → AWS | OIDC federation | IAM role trust policy |
| npm publish | Automation token | npmjs.com → Access Tokens |
| Docker Hub | Access token | Account → Security |
| Docker (ghcr.io) | `GITHUB_TOKEN` | Automatic in Actions |
| Vercel | Deploy token | Account → Tokens |
| AWS CLI (local) | Access key + secret | IAM → Security credentials |
| AWS (CI) | OIDC (preferred) | IAM role + trust policy |
| Stripe/Twilio | API key | Service dashboard |

---

## Practice Exercises

1. Create a second SSH key for a "work" account and configure `~/.ssh/config`
2. Generate a fine-grained PAT with read-only access to one specific repo
3. Test the PAT: `curl -H "Authorization: Bearer TOKEN" https://api.github.com/user`
4. Add Gitleaks to your Husky pre-commit hook
5. Set up OIDC for GitHub Actions → AWS (if on AWS track)

---

## Summary

- **SSH keys** for Git operations — use `~/.ssh/config` for multiple accounts
- **PATs** for API access and CI — use fine-grained with short expiry
- **Deploy keys** for single-repo CI access (no personal account tied)
- **OIDC** for CI → Cloud (most secure — no stored secrets)
- **GitHub App tokens** for org-level automation (not tied to a person)
- Rotate tokens on schedule; revoke immediately if leaked
- Gitleaks in pre-commit prevents accidental commits of secrets
- Never store tokens in source code, .env files committed to git, or messages

---

**Next:** [13.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
