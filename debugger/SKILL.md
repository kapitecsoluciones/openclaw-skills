---
name: debugger
description: Systematic debugging with root cause investigation. Four phases — investigate, analyze, hypothesize, implement. Iron Law — no fixes without confirmed root cause. Use when asked to "debug this", "fix this bug", "why is this broken", "investigate this error", "root cause analysis", or when something stopped working. Proactively suggest when user reports errors or unexpected behavior.
---

# Debugger

Systematic root cause investigation. The Iron Law: **no fix without root cause.**

## When to Trigger

- User reports a bug, error, or unexpected behavior
- Something "stopped working" or "broke"
- User asks "why" something is happening
- Stack traces, error messages, or logs are shared

## Phase 1: Investigate (Gather Evidence)

Collect facts before forming opinions.

1. **Reproduce** — Can you trigger the bug right now?
   ```bash
   # Hit the endpoint, run the test, open the page
   curl -v https://example.com/broken-endpoint 2>&1
   ```

2. **Read logs** — Check the actual error, not the symptom
   ```bash
   # Recent errors
   docker logs <container> --tail 100 2>&1 | grep -i "error\|fatal\|exception"
   # Application logs
   tail -50 /var/log/app.log
   # System
   journalctl -u service-name --since "1 hour ago" | tail -30
   ```

3. **Timeline** — When did it last work? What changed?
   ```bash
   git log --oneline -20
   git diff HEAD~3..HEAD --stat
   ls -lt /path/to/config/ | head -10
   ```

4. **Environment** — Is this env-specific?
   ```bash
   # Check config, env vars, versions
   node --version && npm --version
   cat .env | grep -v "SECRET\|KEY\|PASS\|TOKEN"  # safe subset
   ```

**Output:** List of concrete observations. "The endpoint returns 500", "logs show TypeError at line 47", "last deploy was 3 hours ago". No theories yet.

## Phase 2: Analyze (Find the Root Cause)

Now think.

1. **Narrow the scope** — Binary search approach:
   - Does the bug happen in isolation? (single request, fresh DB)
   - Which layer? (network → server → app → DB → frontend)
   - Which commit introduced it? (`git bisect` if needed)

2. **Read the code** — Follow the actual execution path:
   - Start from the entry point (route handler, event listener)
   - Trace through each function call
   - Check every branch, every early return, every error path
   - Read the types. Read the DB schema. Read the config.

3. **Check assumptions:**
   - Is the data what you think it is? (`console.log`, `var_dump`, `print()`)
   - Is the config loaded? (env vars can silently be undefined)
   - Is the dependency the right version? (`package-lock.json`, `requirements.txt`)
   - Is the DB schema what the code expects? (`DESCRIBE table`, `\d table`)

**Output:** A single sentence root cause. "JWT_SECRET in .env doesn't match the one used to sign existing tokens after the last deploy." Not "there's an auth issue."

## Phase 3: Hypothesize (Verify Before Fixing)

Before writing any fix:

1. **State the hypothesis clearly:**
   > "The bug happens because [X] in [file:line]. When [condition], [bad thing] occurs instead of [expected thing]."

2. **Prove it** — at least one of:
   - Add a targeted log/print that confirms the bad state
   - Write a minimal reproduction (test case, curl command, script)
   - Show the exact line where the logic fails and walk through the values

3. **Check for siblings** — Is this the only place this pattern exists?
   ```bash
   grep -rn "similar_pattern" --include="*.{ts,py,php}" . | grep -v node_modules
   ```

**⚠️ Iron Law checkpoint:** If you cannot explain the root cause in one sentence, go back to Phase 2. Do NOT proceed to fix.

## Phase 4: Implement (Fix + Verify)

1. **Minimal fix** — Change only what's needed. If the fix is >20 lines, reconsider.

2. **Fix the siblings** — If the same bug pattern exists elsewhere, fix all instances.

3. **Add a guard** — If the bug could recur:
   - Input validation at the boundary
   - Type check or assertion
   - Error handling with clear message
   - Test case (if test framework exists)

4. **Verify the fix:**
   ```bash
   # Re-run the exact reproduction from Phase 1
   # Confirm the error is gone
   # Check for regressions (run tests, check related endpoints)
   ```

5. **Report:**
   ```
   ## Bug Fix: [one-line summary]

   **Root cause:** [file:line] — [what was wrong]
   **Fix:** [what changed and why]
   **Verified:** [how you confirmed it works]
   **Siblings fixed:** [other instances of same pattern, or "none found"]
   ```

## Anti-Patterns (Don't Do These)

- ❌ **Shotgun debugging** — Changing random things hoping one works
- ❌ **Fix the symptom** — Wrapping in try/catch without fixing the cause
- ❌ **Skip reproduction** — "I think I know what's wrong" (prove it)
- ❌ **Fix one, miss siblings** — Same bug in 5 files, you fixed 1
- ❌ **Big refactor as a fix** — The bug is 1 line, don't rewrite the module
- ❌ **Blame the framework** — 99% of the time it's your code. Check yours first.

## Rules

- **Iron Law:** No fix without root cause. Period.
- **Evidence over intuition.** Show the log line, the wrong value, the failing request.
- **One sentence root cause.** If you can't say it in one sentence, you don't understand it yet.
- **Minimal reproduction first.** The smaller the repro, the faster the fix.
- **Fix all siblings.** grep for the pattern. Fix every instance.
