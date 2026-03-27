---
name: code-review
description: Pre-deploy code review. Analyzes diffs or entire files for SQL safety, N+1 queries, race conditions, trust boundary violations, error handling gaps, and structural issues. Auto-fixes obvious problems, escalates ambiguous ones. Use when asked to "review this code", "review before deploy", "pre-landing review", "check this diff", "audit this file", or before any deploy/push. Proactively suggest when user is about to deploy or merge.
---

# Code Review

Systematic pre-deploy review. Goal: catch real bugs, not style nits.

## When to Trigger

- User says "review", "check this", "audit", "before I deploy"
- User is about to rsync/push/deploy (suggest proactively)
- After a subagent completes work (verify before deploy)

## Review Process

### Phase 1: Scope

1. Identify what changed: `git diff`, `git diff --staged`, or read specified files
2. List changed files with line counts
3. If >500 lines changed, prioritize: API endpoints > auth > data mutations > UI

### Phase 2: Automated Checks

Run these checks (skip if not applicable):

```bash
# Syntax validation
find . -name "*.ts" -newer .git/index | head -20 | xargs -I{} npx tsc --noEmit {} 2>&1 | head -30
find . -name "*.py" -newer .git/index | head -20 | xargs -I{} python3 -m py_compile {} 2>&1
find . -name "*.php" -newer .git/index | head -20 | xargs -I{} php -l {} 2>&1 | grep -v "No syntax"

# Security quick scan
grep -rn "eval\|exec\|dangerouslySetInnerHTML\|innerHTML\|__proto__\|constructor\[" --include="*.{ts,tsx,js,jsx,py,php}" . | grep -v node_modules | grep -v ".git"

# Hardcoded secrets
grep -rn "sk-\|sk_live\|sk_test\|password.*=.*['\"]" --include="*.{ts,tsx,js,jsx,py,php,env}" . | grep -v node_modules | grep -v ".git" | grep -v ".example"
```

### Phase 3: Manual Analysis

Check each changed file for:

**P0 — Blocks deploy:**
- SQL injection (string concatenation in queries)
- Auth bypass (missing middleware, unchecked tokens)
- Data loss (DELETE/DROP without WHERE, missing transactions)
- Secrets in code (API keys, passwords, tokens)
- Infinite loops / unbounded recursion
- Missing error handling on external calls (DB, API, file I/O)

**P1 — Fix before users notice:**
- N+1 queries (loop with DB call inside)
- Race conditions (shared state without locks, concurrent writes)
- Missing input validation on user-facing endpoints
- Unhandled promise rejections / uncaught exceptions
- CORS misconfiguration
- Missing rate limiting on public endpoints

**P2 — Fix this sprint:**
- Dead code / unreachable branches
- Console.log left in production code
- Missing TypeScript types (any, unknown)
- Inconsistent error response formats
- Missing loading/error states in UI
- Accessibility issues (missing alt, aria labels)

**P3 — Nice to have:**
- Naming clarity
- Code duplication (>10 lines identical)
- Missing comments on complex logic

### Phase 4: Report

Format the report as:

```
## Review: [files/scope]

### 🔴 P0 — Must fix (blocks deploy)
[item]: [file:line] — [what's wrong] — [fix]

### 🟡 P1 — Should fix
[item]: [file:line] — [what's wrong] — [fix]

### 🟢 P2 — Improve
[item]: [file:line] — [what's wrong]

### Summary
- Files reviewed: X
- Issues: X P0, X P1, X P2
- Verdict: ✅ SHIP IT / ⚠️ FIX THEN SHIP / 🛑 DO NOT SHIP
```

### Phase 5: Auto-fix

If user agrees (or for P0 issues):
- Fix P0 issues immediately
- Fix P1 issues if straightforward (<5 lines each)
- Show diff of changes before applying

## Rules

- **Be concrete.** "auth.ts:47 — token check returns undefined when session expires" not "there's an auth issue"
- **Connect to users.** "User will see a 3s spinner on every page load" not "this might be slow"
- **Real numbers.** "N+1 here means ~200ms per page with 50 items" not "could be slow"
- **No style nits** unless they cause bugs. Don't bikeshed semicolons.
- **Auto-fix the obvious.** Missing error handling, console.logs, hardcoded strings — just fix them.
- **Escalate the ambiguous.** If you're not sure it's a bug, ask. Don't silently skip.
