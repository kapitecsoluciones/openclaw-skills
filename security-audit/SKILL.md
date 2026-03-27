---
name: security-audit
description: Security audit with OWASP Top 10, STRIDE threat modeling, secrets archaeology, dependency scanning, and active verification. Two modes — quick (daily, high-confidence only) and deep (monthly, thorough). Use when asked for "security audit", "security review", "threat model", "pentest", "OWASP check", "check for secrets", "dependency audit", or "CSO review". Proactively suggest before launching new public-facing features.
---

# Security Audit

Infrastructure-first security. Two modes: quick (daily use) and deep (monthly).

## Mode Selection

- **Quick mode** (default): High-confidence findings only (8/10+ certainty). ~5 min. Use for pre-deploy checks.
- **Deep mode**: Everything including theoretical risks (2/10+ certainty). ~20 min. Use monthly or before major launches.

User says "quick audit" or "security check" → quick mode.
User says "deep audit", "full security review", "threat model" → deep mode.

## Phase 1: Secrets Archaeology

The most common real vulnerability. Check first.

```bash
# Scan for hardcoded secrets
grep -rn "sk-\|sk_live\|sk_test\|api_key\|apikey\|API_KEY\|SECRET\|password\s*=" \
  --include="*.{ts,tsx,js,jsx,py,php,yaml,yml,json,env,toml,cfg,conf}" . \
  | grep -v node_modules | grep -v ".git" | grep -v ".example" | grep -v "test" \
  | grep -v "placeholder\|TODO\|CHANGE_ME\|your-"

# Check git history for leaked secrets
git log --all --diff-filter=D -- "*.env" "*.pem" "*.key" ".secrets*" 2>/dev/null | head -20
git log -p --all -S "sk-ant\|sk_live\|BEGIN.*PRIVATE" -- . 2>/dev/null | head -40

# Check .gitignore coverage
for f in .env .secrets.json *.pem *.key; do
  git check-ignore -q "$f" 2>/dev/null || echo "⚠️ NOT IGNORED: $f"
done

# Check if secrets are in committed files
git ls-files | xargs grep -l "sk-\|password.*=.*['\"]" 2>/dev/null | grep -v test | grep -v example
```

**Quick mode:** Only flag confirmed secrets (real API keys, real passwords with values).
**Deep mode:** Also flag potential secrets (suspicious variable names, base64 blobs).

## Phase 2: OWASP Top 10 Scan

For each applicable item, check the actual code:

### A01: Broken Access Control
```bash
# Find endpoints without auth middleware
grep -rn "app\.\(get\|post\|put\|delete\|patch\)" --include="*.{ts,js}" . | grep -v "auth\|middleware\|protect"
# Find direct object references
grep -rn "req\.params\.\|req\.query\." --include="*.{ts,js,php}" . | grep -v "validate\|sanitize\|parseInt"
```

### A02: Cryptographic Failures
```bash
# Weak algorithms
grep -rn "md5\|sha1\|DES\|RC4" --include="*.{ts,js,py,php}" . | grep -v node_modules
# HTTP in production
grep -rn "http://" --include="*.{ts,js,py,php,env}" . | grep -v localhost | grep -v "127.0.0.1" | grep -v node_modules
```

### A03: Injection
```bash
# SQL string concatenation
grep -rn "query.*+.*req\.\|query.*\${\|query.*%s\|query.*\.format" --include="*.{ts,js,py,php}" . | grep -v node_modules
# Command injection
grep -rn "exec(\|execSync\|system(\|popen\|subprocess\.call\|shell_exec" --include="*.{ts,js,py,php}" . | grep -v node_modules
# XSS vectors
grep -rn "innerHTML\|dangerouslySetInnerHTML\|v-html\|document\.write" --include="*.{ts,tsx,js,jsx,vue}" . | grep -v node_modules
```

### A05: Security Misconfiguration
```bash
# Debug mode in production
grep -rn "DEBUG.*=.*[Tt]rue\|debug.*:.*true\|NODE_ENV.*development" --include="*.{env,json,yaml,toml}" .
# CORS wildcard
grep -rn "Access-Control-Allow-Origin.*\*\|cors({.*origin.*true\|cors()" --include="*.{ts,js,py,php}" . | grep -v node_modules
# Default credentials
grep -rn "admin.*admin\|root.*root\|test.*test123\|password.*password" --include="*.{ts,js,py,php,env,json}" . | grep -v node_modules | grep -v ".example"
```

### A07: Auth Failures
```bash
# Missing rate limiting on auth
grep -rn "login\|signin\|authenticate\|reset.*password" --include="*.{ts,js,py,php}" . | grep -v node_modules | grep -v test
# JWT without expiry
grep -rn "jwt\.sign\|encode.*jwt\|JWT" --include="*.{ts,js,py,php}" . | grep -v "expiresIn\|exp\|ttl"
```

**Quick mode:** Only check A01, A03, A05 (highest real-world impact).
**Deep mode:** All items + A04 (Insecure Design), A06 (Vulnerable Components), A08 (Data Integrity), A09 (Logging), A10 (SSRF).

## Phase 3: Dependency Audit

```bash
# Node.js
[ -f package-lock.json ] && npm audit --production 2>/dev/null | tail -20
[ -f yarn.lock ] && yarn audit --groups dependencies 2>/dev/null | tail -20

# Python
[ -f requirements.txt ] && pip audit -r requirements.txt 2>/dev/null | tail -20

# Check for outdated critical deps
[ -f package.json ] && npx npm-check-updates -f "express,next,react,vue,django,flask,fastapi" 2>/dev/null
```

**Quick mode:** Only critical/high severity.
**Deep mode:** All severities + license check + transitive dependency analysis.

## Phase 4: STRIDE Threat Model (Deep Mode Only)

For each component (frontend, API, DB, auth, file storage):

| Threat | Question | Check |
|--------|----------|-------|
| **S**poofing | Can someone pretend to be another user? | Auth mechanism, session management |
| **T**ampering | Can someone modify data in transit/at rest? | HTTPS, input validation, DB permissions |
| **R**epudiation | Can someone deny their actions? | Audit logs, request logging |
| **I**nformation Disclosure | Can someone access data they shouldn't? | Access control, error messages, API responses |
| **D**enial of Service | Can someone make the system unavailable? | Rate limiting, resource limits, timeouts |
| **E**levation of Privilege | Can someone gain admin access? | Role checks, privilege escalation paths |

## Phase 5: Active Verification (Deep Mode Only)

Actually test, don't just grep:

```bash
# Test auth bypass
curl -s -o /dev/null -w "%{http_code}" https://target.com/api/admin/users
curl -s -o /dev/null -w "%{http_code}" -H "Authorization: Bearer invalid" https://target.com/api/protected

# Test CORS
curl -s -H "Origin: https://evil.com" -I https://target.com/api/endpoint | grep -i "access-control"

# Test rate limiting
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code} " https://target.com/api/login -d '{"email":"test@test.com","password":"wrong"}'; done
echo ""

# Test error disclosure
curl -s https://target.com/api/nonexistent 2>&1 | grep -i "stack\|trace\|debug\|error.*at "
```

## Report Format

```
## Security Audit: [project/scope]
**Mode:** Quick / Deep
**Date:** YYYY-MM-DD

### 🔴 Critical (fix immediately)
- [OWASP-A0X] [file:line] — [finding] — [fix]

### 🟡 High (fix this week)
- [finding] — [file:line] — [recommendation]

### 🟢 Medium (fix this month)
- [finding] — [recommendation]

### ℹ️ Info (deep mode only)
- [observation]

### Summary
- Secrets: X found / X in .gitignore
- OWASP: X critical, X high, X medium
- Dependencies: X vulnerabilities (X critical)
- STRIDE threats: X identified
- **Overall risk: LOW / MEDIUM / HIGH / CRITICAL**
```

## Rules

- **Verify, don't assume.** Run the grep. Hit the endpoint. Check the git history.
- **Real findings only** (quick mode). Don't waste time with "theoretically possible if..."
- **File and line number.** Always. "There might be an injection somewhere" is useless.
- **Fix suggestions must be concrete.** Show the parameterized query, not "use parameterized queries."
- **Check git history.** Secrets removed from code may still be in git.
- **No security theater.** Don't recommend things that sound good but don't help (e.g., "implement a WAF" for a 3-page SPA).
