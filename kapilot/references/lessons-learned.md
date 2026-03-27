# Lessons Learned

Log improvements after each pipeline run. Date + project + learning.

---

## 2026-03-24 — Kapi POS (Netcom Next) — First Full Run

**Stats:** 22/74 tasks in ~15 hours. Phase 0 (12 tasks) + Phase 1 partial (10/17 tasks). 27 ticks total, 3 errors (2 rate limits, 1 timeout).

### Interval & Timing

- **30 min was too slow.** Tasks averaged 3-8 min for Phase 0, 7-12 min for Phase 1. Dead time ~20 min/tick.
- **15 min is the sweet spot.** Nearly tripled effective throughput. Rate limits hit twice but pipeline self-recovered on next tick.
- **Timeout 600s too short for Phase 1.** Tasks with 10+ files and tests need up to 12 min. Bumped to 900s — no more timeouts after that.
- **Real throughput:** ~1 task per 13 min average (including reviews). Phases with simple CRUD modules run faster.

### Combining Steps (EXECUTE + REVIEW_1)

- **Works great for <500 LOC tasks.** Phase 0 scaffolding, config files, wrappers.
- **Phase 1 tasks naturally combined.** Sonnet consistently did EXECUTE+R1+R2 in a single tick for medium tasks (300-800 LOC). The 3-tick-minimum rule was over-conservative.
- **New heuristic:** Let the subagent decide. If it completes EXECUTE and has budget left, do R1 immediately. Explicit instruction: "Si la tarea es <500 LOC, intenta EXECUTE + REVIEW_1 en el mismo tick."

### Model Choice

- **Sonnet handles Phase 0 + Phase 1 perfectly.** Scaffolding, CRUD, components, hooks, stores — all clean on first pass.
- **Not yet tested on CFDI/financial logic** — Phase 2 will be the real test. Keep Opus as fallback option.
- **Token usage:** 35K-60K tokens per tick. At 15 min intervals, ~240 ticks/day theoretical max (won't hit this — rate limits).

### Task Sizing (Validated)

| Actual Size | Files | LOC | Ticks Taken | Notes |
|---|---|---|---|---|
| Tiny (scaffold) | 5-8 | <200 | 1 | Monorepo, Docker, CI/CD |
| Small (config/wrapper) | 3-5 | 200-400 | 1 | PostHog, env validation, error handlers |
| Medium (module) | 5-10 | 500-1200 | 1-2 | Products, Customers, Catalogs, Suppliers |
| Large (UI component) | 10-15 | 1200-1500 | 1-2 | Cart+Payment, PromotionEngine |
| Too large | >15 | >1500 | Split! | — |

**Key finding:** The "minimum 3 ticks" assumption was wrong. Sonnet consistently delivers EXECUTE→R1→R2→DONE in 1-2 ticks when the task is well-defined. The template should reflect this.

### Rate Limits

- Hit at ticks ~6-7 (back to back after fast Phase 0 tasks).
- Pipeline survived — next tick retried and succeeded.
- **No code corruption** from rate limit interruptions — the state machine is resilient.
- At 15 min intervals with Sonnet, expect ~1 rate limit hit per 6-8 hours.

### Source Code Audit

- **Critical step missing from skill:** Before starting the pipeline, audit the source against the plan.
- The plan said 89 SPs, reality was 79. Said 241K JS, was 339K. Said 18 areas, was 20.
- **+120K LOC undiscovered** — would have caused Phase 3-5 underestimation.
- **New rule:** Always run SOURCE_AUDIT_REPORT before activating pipeline. Add to Quick Start.

### BITACORA Improvements

- Sync BITACORA.md to repo on every DONE (not just at end) — allows monitoring from GitHub.
- The Estado Global table is critical — subagent reads it first to orient.
- Tick history table grows fast (27+ rows) — consider a max visible rows + archive pattern.
- **Total task count MUST be updated** when plan changes mid-run (we went 73→74).

### Review Quality

- R1 (correctness) caught real issues: missing env vars in test jobs, import conflicts, type mismatches.
- R2 (adversarial) caught: SQL injection vectors, unhandled empty states, missing CORS config, race conditions in cache.
- **R2 is worth the cost.** Even when it only adds 1-2 fixes, those fixes prevent real bugs.
- However, for trivial tasks (config, exports, scaffolding), R2 is overkill. Consider skipping for tasks <200 LOC.

### Pipeline Resilience

- 3 errors in 27 ticks = 89% success rate. All errors were infrastructure (rate limit, timeout), not code bugs.
- Zero BLOCKED tasks — every task passed reviews.
- The "Rule of 3" (block after 3 failures) was never triggered — good sign for the state machine design.
- Consecutive error counter reset properly after each success.

### What to Improve Next

1. **Adaptive interval:** Start at 15 min, if 2 consecutive rate limits → auto-increase to 20 min for next 4 ticks.
2. **Phase-complete notifications:** Enable `delivery: announce` for phase boundaries only.
3. **Parallel review:** For independent modules, could run R1 and R2 in same tick (but not worth the complexity yet).
4. **Test accumulation tracking:** Log total test count in Estado Global — useful for quality metrics.
5. **Auto-deploy plan updates:** When plan version changes, auto-deploy HTML to kapitec.pro.
