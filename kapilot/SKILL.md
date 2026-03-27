---
name: kapilot
description: >
  Autonomous development pipeline with cron-driven execution and triple review.
  Converts a plan, spec, or task list into a self-running pipeline that writes code,
  reviews it (correctness + security + scope drift), verifies with QA, commits, and
  advances to the next task. Use when: "run this automatically", "build while I sleep",
  "autonomous pipeline", "cron development", "auto-build", "execute the plan",
  "arranca las fases", "que se haga solo", "pipeline autónomo", "activa el kapilot",
  "ponlo en kapilot", "kapilot". NOT for: one-off coding tasks, quick fixes, or
  interactive pair-programming.
---

# Kapilot — Autonomous Development Pipeline

Turns a plan into running code, autonomously. You sleep, it ships.

## Overview

Kapilot is a cron-driven pipeline that executes a development plan phase by phase.
Each phase goes through: **Build → Review → Verify → Commit → Advance**.

It uses three companion skills for quality gates:
- `code-review` — P0/P1/P2 issue detection, auto-fix
- `security-audit` — OWASP quick scan, secrets check
- `debugger` — Root cause investigation when tests fail

## When to Activate

User says any of: "kapilot", "autonomous", "build while I sleep", "execute the plan",
"arranca las fases", "que se haga solo", "pipeline autónomo".

## Prerequisites

Before starting, verify:
1. **Plan exists** — A file with clear phases/tasks (PLAN.md, plan.md, or specified file)
2. **Repo initialized** — `git init` done, working directory clean
3. **Environment ready** — Dependencies installed, build commands work
4. **Bitácora created** — Progress log at `BITACORA.md` (see template in references/)

## Pipeline Architecture

```
┌─────────────────────────────────────────────────┐
│                  CRON TRIGGER                     │
│          (every N minutes, isolated session)       │
├─────────────────────────────────────────────────┤
│                                                   │
│  1. READ STATE     → bitácora + plan + git log    │
│  2. BUILD          → implement current phase      │
│  3. REVIEW (R1)    → code-review skill            │
│  4. SECURITY (R2)  → security-audit quick mode    │
│  5. SCOPE CHECK    → plan items vs actual diff    │
│  6. VERIFY         → build/test/lint pass?        │
│  7. COMMIT         → atomic commit per phase      │
│  8. ADVANCE        → update bitácora, next phase  │
│  9. REPORT         → notify user of progress      │
│                                                   │
└─────────────────────────────────────────────────┘
```

## Phase Execution (Detail)

### Step 1: Read State

```bash
# What phase are we on?
cat BITACORA.md | grep "CURRENT_PHASE"

# What does the plan say for this phase?
cat PLAN.md  # or specified plan file

# What's already done?
git log --oneline -20
git diff --stat
```

Parse the plan to extract actionable items for the current phase:
- Checkbox items (`- [ ] ...`)
- Numbered steps under implementation headings
- File-level specifications ("Create X", "Modify Y")
- Test requirements

### Step 2: Build

Implement the current phase. Rules:
- **One phase at a time.** Never skip ahead.
- **Follow the plan literally.** Don't add features not in the plan.
- **Small files.** If a file exceeds 300 lines, split it.
- **Working state.** After each phase, the app should build and run.

### Step 3: Code Review (R1)

Apply the `code-review` skill methodology:

**P0 checks (blocks commit):**
- SQL injection, auth bypass, data loss potential
- Secrets in code (API keys, passwords, tokens)
- Missing error handling on external calls
- Infinite loops, unbounded recursion

**P1 checks (fix before advancing):**
- N+1 queries
- Race conditions
- Missing input validation
- Unhandled promise rejections

**P2 checks (log but don't block):**
- Dead code, console.logs
- Missing types
- Accessibility gaps

**Auto-fix:** P0 and straightforward P1 issues. Log all fixes in bitácora.

**If R1 finds P0 issues that can't be auto-fixed → STOP pipeline, notify user.**

### Step 4: Security Scan (R2)

Apply the `security-audit` skill in quick mode:

```bash
# Secrets check
grep -rn "sk-\|api_key\|password\s*=" --include="*.{ts,js,py,php}" . \
  | grep -v node_modules | grep -v test

# Injection vectors
grep -rn "eval\|exec\|innerHTML\|dangerouslySetInnerHTML" --include="*.{ts,tsx,js,jsx}" . \
  | grep -v node_modules

# CORS
grep -rn "Access-Control-Allow-Origin.*\*" --include="*.{ts,js,py,php}" .
```

**If critical security issue found → STOP pipeline, notify user.**

### Step 5: Scope Drift Check

Cross-reference plan items against the actual diff:

1. Extract all actionable items from the current phase in the plan
2. Run `git diff --stat` and `git diff` to see what was actually built
3. Classify each plan item:
   - **DONE** — Clear evidence in diff
   - **PARTIAL** — Started but incomplete
   - **NOT DONE** — No evidence in diff
   - **EXTRA** — Built but not in plan (scope creep)

Report in bitácora:
```
SCOPE: 8/10 DONE, 1 PARTIAL, 1 NOT DONE, 0 EXTRA
```

**If >20% NOT DONE → don't advance, re-attempt.**
**If EXTRA items exist → log warning, continue (don't remove working code).**

### Step 6: Verify

```bash
# Build check
npm run build 2>&1 || yarn build 2>&1 || make build 2>&1

# Test check (if tests exist)
npm test 2>&1 || pytest 2>&1 || make test 2>&1

# Lint (if configured)
npm run lint 2>&1 || true
```

**If build fails → apply `debugger` skill methodology:**
1. Read the error (don't guess)
2. Find the root cause (one sentence)
3. Minimal fix
4. Verify fix
5. Log in bitácora

**If build fails 3 times → STOP pipeline, notify user (Rule of 3).**

### Step 7: Commit

```bash
git add -A
git commit -m "Phase N: [description from plan]

- [key items implemented]
- Review: R1 pass, R2 pass
- Scope: X/Y items done
- Build: ✅ Tests: ✅"
```

Push if remote is configured:
```bash
git push origin $(git branch --show-current) 2>/dev/null || true
```

### Step 8: Advance

Update bitácora:
```markdown
## Phase N — [Title]
- **Status:** ✅ COMPLETE
- **Started:** YYYY-MM-DD HH:MM UTC
- **Completed:** YYYY-MM-DD HH:MM UTC
- **Commit:** [hash]
- **R1 (Code Review):** PASS — 0 P0, 2 P1 (auto-fixed), 3 P2 (logged)
- **R2 (Security):** PASS — no critical findings
- **Scope:** 10/10 DONE, 0 PARTIAL, 0 NOT DONE
- **Build/Test:** ✅/✅
- **Notes:** [anything notable]

CURRENT_PHASE: N+1
```

### Step 9: Report

Notify user via delivery mechanism (announce to chat):
```
✅ Phase N complete — [title]
Commit: [hash]
Review: R1 ✅ R2 ✅ | Scope: 10/10 | Build ✅
Next: Phase N+1 — [title]
```

## Cron Setup

Create the cron job when user activates kapilot:

```
Schedule: every 15-30 minutes (configurable)
Model: anthropic/claude-sonnet-4-6 (execution model)
Session: isolated (each run is fresh)
Delivery: announce (notify user on completion)
```

The cron job message should include:
- Path to plan file
- Path to bitácora
- Working directory
- Current phase number

## Stop Conditions

The pipeline STOPS (does not schedule next run) when:
1. **All phases complete** → Final report, celebrate 🎉
2. **P0 security/code issue** that can't be auto-fixed
3. **Build fails 3 times** (Rule of 3)
4. **User says stop** (cron disabled)
5. **Scope: >50% NOT DONE** after re-attempt

## Rules

1. **One phase per cron run.** Never rush through multiple phases.
2. **Plan is law.** Don't add features not in the plan. Don't skip items.
3. **Review before commit.** Never commit without R1 + R2 passing.
4. **Working state always.** After each commit, the app must build.
5. **Log everything.** The bitácora is the source of truth.
6. **Fail loud.** If something's wrong, stop and tell the user. Don't bury errors.
7. **No hallucinated tests.** If tests don't exist, say so. Don't pretend they pass.
8. **Scope honesty.** If something's NOT DONE, say so. Don't mark PARTIAL as DONE.

## Bitácora Template

See `references/bitacora-template.md` for the full template.

## Pipeline Instructions

See `references/pipeline-instructions.md` for detailed cron setup instructions.

## Lessons Learned

See `references/lessons-learned.md` for known issues and best practices from previous runs.
