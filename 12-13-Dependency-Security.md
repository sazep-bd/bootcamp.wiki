# 12.13 Dependency Security and Vulnerability Scanning

## Why This Matters

Your app depends on hundreds of packages. Any one of them could have a known security vulnerability — and attackers actively scan for apps using vulnerable versions. Dependency security is not optional; it's a daily responsibility.

> **Video:** [npm Audit and Security — Fixing Vulnerabilities](https://www.youtube.com/watch?v=POAn_JwKna0) — Kodaps Academy

> **Video:** [GitHub Dependabot Explained](https://www.youtube.com/watch?v=TnkMt9Rgx74) — GitHub

---

## Detection: Finding Vulnerabilities

### npm audit (Built-In)

```bash
# Scan your project for known vulnerabilities
npm audit

# Output:
# found 3 vulnerabilities (1 low, 1 moderate, 1 high)
#
# ┌───────────────┬──────────────────────────────────────────────────────┐
# │ high          │ Prototype Pollution in lodash                        │
# ├───────────────┼──────────────────────────────────────────────────────┤
# │ Package       │ lodash                                                │
# │ Vulnerability │ https://github.com/advisories/GHSA-jf85-cpcp-j695   │
# │ Patched in    │ >=4.17.21                                            │
# │ Dependency of │ my-library                                            │
# │ Path          │ my-library > old-utils > lodash                       │
# └───────────────┴──────────────────────────────────────────────────────┘

# JSON output (for CI parsing)
npm audit --json
```

### pnpm audit

```bash
pnpm audit
```

### GitHub Dependabot (Automatic)

GitHub scans your repos automatically and creates PRs to fix vulnerable dependencies:

1. Repository → **Settings** → **Code security and analysis**
2. Enable:
   - **Dependency graph** ✅
   - **Dependabot alerts** ✅
   - **Dependabot security updates** ✅ (auto-creates PRs)
   - **Dependabot version updates** ✅ (optional — keeps deps current)

**`.github/dependabot.yml`:**

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 10
    groups:
      development:
        dependency-type: "development"
      production:
        dependency-type: "production"
    commit-message:
      prefix: "chore(deps):"
```

Dependabot will:
- Alert you about vulnerabilities in the Security tab
- Auto-create PRs that bump vulnerable packages
- Group related updates (fewer PRs to review)

---

## Fixing Vulnerabilities

### Option 1: Direct Update (Best Case)

If the vulnerability is in YOUR direct dependency:

```bash
# Update to the patched version
npm install lodash@latest

# Or update everything to latest compatible versions
npm update
```

### Option 2: npm audit fix (Automatic)

```bash
# Fix what can be fixed automatically (safe — respects semver)
npm audit fix

# Force fix (may include breaking changes — test after!)
npm audit fix --force
```

### Option 3: Overrides (Force a Transitive Dependency Version)

When the vulnerability is in a **nested** dependency (a dependency of a dependency) and the parent package hasn't updated:

```
your-app → some-library@2.0.0 → vulnerable-pkg@1.0.0 (has CVE!)
```

**package.json overrides (npm 8.3+):**

```json
{
  "overrides": {
    "vulnerable-pkg": ">=1.2.0"
  }
}
```

**pnpm overrides:**

```json
{
  "pnpm": {
    "overrides": {
      "vulnerable-pkg": ">=1.2.0"
    }
  }
}
```

**Yarn resolutions:**

```json
{
  "resolutions": {
    "vulnerable-pkg": ">=1.2.0",
    "some-library/vulnerable-pkg": ">=1.2.0"
  }
}
```

Then reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
npm audit  # Should show 0 vulnerabilities now
```

> **Note:** Overrides/resolutions force a version even if the parent package says it needs an older one. This can break things — always test after applying overrides. But it's the correct approach when a transitive dependency has a CVE and the parent hasn't released a fix yet.

### Option 4: Replace the Package

If a package is abandoned and won't be patched:

```bash
# Find what depends on it
npm ls vulnerable-pkg

# Replace with an alternative
npm uninstall old-library
npm install modern-alternative
```

### Option 5: Ignore (Documented Acceptance)

Sometimes a vulnerability doesn't apply to your usage (e.g., a regex DoS in a CLI tool you only run in CI):

```bash
# Create an audit exceptions file
# .nsprc or use npm audit --omit=dev
```

Document WHY you're accepting the risk:

```json
// package.json
{
  "auditConfig": {
    "ignore": {
      "GHSA-xxxx-yyyy-zzzz": {
        "reason": "Only affects server-side usage; we use this client-side only",
        "expires": "2025-12-31"
      }
    }
  }
}
```

---

## Pipeline: Block PRs with Vulnerabilities

### GitHub Actions — Audit on Every PR

**.github/workflows/security.yml:**

```yaml
name: Security Audit

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  audit:
    name: Dependency Audit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Run npm audit
        run: npm audit --audit-level=high
        # Fails the job (blocks PR) if HIGH or CRITICAL vulnerabilities found
        # Options: low, moderate, high, critical
```

This **blocks the PR from merging** if any high/critical vulnerability is present.

### More Granular: Audit with Reporting

```yaml
      - name: Run audit
        run: |
          npm audit --json > audit-results.json || true
          HIGH=$(cat audit-results.json | jq '.metadata.vulnerabilities.high')
          CRITICAL=$(cat audit-results.json | jq '.metadata.vulnerabilities.critical')
          
          echo "High: $HIGH, Critical: $CRITICAL"
          
          if [ "$CRITICAL" -gt 0 ]; then
            echo "❌ CRITICAL vulnerabilities found! Blocking PR."
            exit 1
          fi
          
          if [ "$HIGH" -gt 0 ]; then
            echo "⚠️ HIGH vulnerabilities found. Review required."
            exit 1
          fi
          
          echo "✅ No high/critical vulnerabilities"

      - name: Upload audit report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: audit-report
          path: audit-results.json
```

---

## Weekly Scheduled Scan

Run a full scan weekly (catches new CVEs published after your last deploy):

**.github/workflows/weekly-security-scan.yml:**

```yaml
name: Weekly Security Scan

on:
  schedule:
    - cron: "0 9 * * 1"  # Every Monday at 9 AM UTC
  workflow_dispatch:       # Manual trigger button

jobs:
  full-scan:
    name: Full Dependency Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: npm audit
        id: audit
        run: |
          npm audit --json > audit-report.json 2>&1 || true
          VULNS=$(cat audit-report.json | jq '.metadata.vulnerabilities | .high + .critical')
          echo "vulns=$VULNS" >> $GITHUB_OUTPUT
          
          if [ "$VULNS" -gt 0 ]; then
            echo "⚠️ Found $VULNS high/critical vulnerabilities"
          else
            echo "✅ No high/critical vulnerabilities"
          fi

      - name: Create issue if vulnerabilities found
        if: steps.audit.outputs.vulns > 0
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const report = JSON.parse(fs.readFileSync('audit-report.json', 'utf8'));
            const vulns = report.vulnerabilities || {};
            
            let body = '## 🚨 Weekly Security Scan — Vulnerabilities Found\n\n';
            body += '| Package | Severity | Description | Fix |\n';
            body += '|---------|----------|-------------|-----|\n';
            
            for (const [name, data] of Object.entries(vulns)) {
              if (data.severity === 'high' || data.severity === 'critical') {
                body += `| ${name} | ${data.severity} | ${data.via[0]?.title || 'N/A'} | ${data.fixAvailable ? 'Yes' : 'Manual'} |\n`;
              }
            }
            
            body += '\n### How to Fix\n';
            body += '1. Run `npm audit fix`\n';
            body += '2. If that doesn\'t work, check if `overrides` in package.json can force a safe version\n';
            body += '3. See [12.13 Dependency Security](../../wiki/12-13-Dependency-Security) for detailed fix strategies\n';
            
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `🚨 Security: ${report.metadata.vulnerabilities.high + report.metadata.vulnerabilities.critical} high/critical vulnerabilities found`,
              body: body,
              labels: ['security', 'dependencies']
            });

      - name: Notify Slack (optional)
        if: steps.audit.outputs.vulns > 0
        uses: 8398a7/action-slack@v3
        with:
          status: custom
          custom_payload: |
            {
              "text": "🚨 Weekly Security Scan found vulnerabilities!",
              "attachments": [{
                "color": "#ff0000",
                "fields": [
                  { "title": "Vulnerabilities", "value": "${{ steps.audit.outputs.vulns }} high/critical", "short": true },
                  { "title": "Action", "value": "Review and fix ASAP" }
                ]
              }]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Advanced: Snyk Integration

**Snyk** is a commercial tool (free tier) that provides deeper scanning than npm audit:

```yaml
      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

Snyk also scans for:
- License compliance issues
- Vulnerabilities in Docker images
- IaC (Terraform/CloudFormation) misconfigurations
- Code-level security issues

---

## Open Source Security Tools for Pipelines

Beyond `npm audit` and Snyk, these free open-source tools can run in your GitHub Actions pipeline:

### Trivy (Aqua Security)

The most popular open-source vulnerability scanner. Scans dependencies, Docker images, IaC files, and secrets — all in one tool.

> **Official docs:** https://trivy.dev

```yaml
      - name: Trivy — Scan dependencies
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: "fs"
          scan-ref: "."
          severity: "HIGH,CRITICAL"
          exit-code: "1"  # Fail the build
          format: "table"

      - name: Trivy — Scan Docker image
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: "myapp:latest"
          severity: "HIGH,CRITICAL"
          exit-code: "1"
          format: "sarif"
          output: "trivy-results.sarif"

      # Upload results to GitHub Security tab
      - name: Upload Trivy results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: "trivy-results.sarif"
```

**What Trivy scans:**
| Mode | What it finds |
|------|---------------|
| `fs` (filesystem) | Vulnerable npm/pip/gem packages in lock files |
| `image` | Vulnerabilities in Docker images (OS + app deps) |
| `config` | Misconfigurations in Terraform, CloudFormation, Dockerfile |
| `secret` | Hardcoded secrets (API keys, passwords) |

### OSV-Scanner (Google)

Google's open-source vulnerability scanner. Uses the OSV database (which powers `npm audit`).

> **Official docs:** https://google.github.io/osv-scanner

```yaml
      - name: OSV-Scanner
        uses: google/osv-scanner-action/osv-scanner-action@v2
        with:
          scan-args: |-
            --lockfile=package-lock.json
            --format=json
            --output=osv-results.json
```

**Why use OSV-Scanner over npm audit:**
- Scans multiple ecosystems simultaneously (npm + pip + go + rust)
- Uses the OSV database (same as GitHub Advisory Database)
- Better monorepo support
- Can scan SBOM (Software Bill of Materials) files

### Socket.dev (Supply Chain Attacks)

Detects suspicious package behavior — typosquatting, install scripts running arbitrary code, obfuscated code, telemetry. npm audit only finds known CVEs; Socket catches zero-days.

> **Official docs:** https://docs.socket.dev

```yaml
      - name: Socket Security — Detect supply chain risks
        uses: SocketDev/socket-security-action@v1
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

Socket flags:
- Packages with install scripts (`postinstall` running shell commands)
- Obfuscated/minified source code in packages
- Network access in unexpected packages
- Known typosquatting patterns (`lod-ash` instead of `lodash`)

### GitHub CodeQL (SAST — Static Analysis)

Finds vulnerabilities in YOUR code (not dependencies). Detects SQL injection, XSS, path traversal, etc.

> **Official docs:** https://codeql.github.com

```yaml
name: CodeQL Analysis

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1"  # Weekly

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

**What CodeQL finds in your code:**
- SQL injection (string concatenation in queries)
- Cross-site scripting (XSS — unescaped user input)
- Path traversal (`../../../etc/passwd`)
- Prototype pollution
- Regex denial of service (ReDoS)
- Insecure randomness

Results appear in: Repository → **Security** tab → **Code scanning alerts**

### Gitleaks (Secret Detection)

Prevents accidentally committing API keys, tokens, passwords:

> **Official docs:** https://github.com/gitleaks/gitleaks

```yaml
      - name: Gitleaks — Detect secrets
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Catches patterns like:
- `AKIA...` (AWS access keys)
- `ghp_...` (GitHub tokens)
- `sk-...` (OpenAI/Stripe keys)
- Private keys, connection strings
- `.env` files accidentally committed

### OWASP Dependency-Check

Long-standing open-source tool, comprehensive CVE database:

> **Official docs:** https://owasp.org/www-project-dependency-check/

```yaml
      - name: OWASP Dependency-Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          path: "."
          format: "HTML"
          args: >-
            --failOnCVSS 7
            --enableExperimental

      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: dependency-check-report
          path: reports/
```

---

## Complete Security Pipeline (All Tools Together)

**.github/workflows/security-full.yml:**

```yaml
name: Full Security Scan

on:
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 9 * * 1"  # Weekly Monday 9 AM
  workflow_dispatch:

jobs:
  # 1. Dependencies (known CVEs)
  dependency-audit:
    name: Dependency Vulnerabilities
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci

      - name: npm audit
        run: npm audit --audit-level=high

      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          severity: HIGH,CRITICAL
          exit-code: "1"

  # 2. Code quality (SAST)
  code-analysis:
    name: Static Code Analysis
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript
      - uses: github/codeql-action/analyze@v3

  # 3. Secrets detection
  secrets-scan:
    name: Secret Leak Detection
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for scanning
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # 4. Supply chain (suspicious packages)
  supply-chain:
    name: Supply Chain Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SocketDev/socket-security-action@v1
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}

  # 5. Docker image (if applicable)
  container-scan:
    name: Container Security
    runs-on: ubuntu-latest
    if: hashFiles('Dockerfile') != ''
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t myapp:scan .
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:scan
          severity: HIGH,CRITICAL
          exit-code: "1"
          format: sarif
          output: container-results.sarif
      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: container-results.sarif
```

---

## Tool Comparison

| Tool | What it scans | Cost | Setup |
|------|--------------|------|-------|
| **npm audit** | npm packages (CVEs) | Free (built-in) | Zero — just run it |
| **Trivy** | Deps + Docker + IaC + secrets | Free (open source) | One action step |
| **OSV-Scanner** | Multi-ecosystem deps | Free (Google) | One action step |
| **CodeQL** | Your source code (SAST) | Free for public repos | Init + analyze steps |
| **Gitleaks** | Secrets in git history | Free (open source) | One action step |
| **Socket.dev** | Supply chain attacks | Free tier | One action step |
| **OWASP Dep-Check** | CVEs (comprehensive DB) | Free (open source) | One action step |
| **Snyk** | Deps + Docker + IaC + code | Free tier (limited) | Token required |
| **Dependabot** | npm packages (auto-PRs) | Free (GitHub native) | Config file |

### Minimum Viable Security Pipeline

For most projects, start with:

```
1. npm audit --audit-level=high     (block PRs)
2. Gitleaks                         (catch secrets)
3. Dependabot                       (auto-fix PRs)
```

Then add as you grow:

```
4. CodeQL                           (find code vulnerabilities)
5. Trivy                            (Docker + IaC scanning)
6. Socket.dev                       (supply chain protection)
```

---

## Understanding Severity Levels

| Level | What It Means | Action |
|-------|--------------|--------|
| **Critical** | Remote code execution, data exposure | Fix immediately (block deploys) |
| **High** | Significant impact, exploitable | Fix within days (block PRs) |
| **Moderate** | Requires unusual conditions to exploit | Fix in next sprint |
| **Low** | Minimal impact | Fix when convenient |

### Pipeline Policy

```
Critical → Block PR + Alert team immediately
High     → Block PR + Must fix before merge
Moderate → Warning in PR (don't block)
Low      → Informational only
```

---

## Complete Security Pipeline Strategy

```
1. PR opened
   └→ npm audit (block if high/critical) ← YOU ARE HERE
   └→ Tests pass
   └→ Lint passes
   └→ ✅ Merge allowed

2. Weekly scan (Monday 9 AM)
   └→ Full npm audit
   └→ Auto-create issue if vulnerabilities found
   └→ Slack notification

3. Dependabot (always running)
   └→ Auto-PR when new CVE published for your deps
   └→ Team reviews and merges

4. Before deploy
   └→ Final audit check in CD pipeline
   └→ Block deploy if critical
```

---

## Practice Exercise

1. Run `npm audit` on one of your bootcamp projects — how many vulnerabilities?
2. Try `npm audit fix` — did it resolve them?
3. If not, find the vulnerable package with `npm ls <package>` and add an `overrides` entry
4. Create the `.github/workflows/security.yml` pipeline that blocks PRs
5. Create the weekly scan workflow and test with `workflow_dispatch`
6. Enable Dependabot on your repo (Settings → Code security)

---

## Summary

- `npm audit` detects known vulnerabilities in your dependency tree
- **Fix strategies:** direct update → `npm audit fix` → `overrides`/`resolutions` → replace → accept (documented)
- **Overrides** force a safe version of nested dependencies (npm 8.3+)
- **Block PRs** with `npm audit --audit-level=high` in GitHub Actions
- **Weekly scans** catch new CVEs and auto-create issues
- **Dependabot** auto-creates PRs when patches are available
- Critical/High = block merges; Moderate = warn; Low = info only
- **Snyk** for advanced scanning (license, Docker, IaC)

---

**Next:** [13.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)
