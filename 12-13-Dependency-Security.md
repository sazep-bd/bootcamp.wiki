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
