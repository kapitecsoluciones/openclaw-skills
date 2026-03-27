<p align="center">
  <img src="logo.png" alt="Kapilot" width="280" />
</p>

<h3 align="center">Autonomous Development Pipeline for OpenClaw</h3>

<p align="center">
  Builds your code while you sleep. ⚡
</p>

---

## What is Kapilot?

An [OpenClaw](https://openclaw.ai) skill that turns any migration plan, technical spec, or task list into a self-running development pipeline.

- 🔄 **Cron-driven** — ticks every 15 min, no human needed
- ✅ **Double review** — correctness + adversarial review before every commit
- 📋 **Bitácora** — append-only execution log tracks every action
- 🛡️ **Rule of 3** — auto-blocks after 3 failed reviews, no broken code shipped
- 📊 **Proven** — 22/74 tasks completed autonomously on first real project (Kapi POS migration)

## Install

```bash
openclaw skill add kapitecsoluciones/kapilot
```

## How it works

```
CRON tick (every 15 min)
  └→ Read BITACORA.md (execution log)
     └→ Identify current task + state
        └→ EXECUTE → REVIEW_1 → REVIEW_2 → COMMIT → next task
```

Each task follows the state machine: `PENDING → EXECUTING → REVIEW_1 → REVIEW_2 → DONE`

Small tasks (<500 LOC) often complete the full cycle in a single tick.

## Performance (real data)

| Metric | Value |
|---|---|
| Tasks/hour | 4-5 |
| Success rate | 100% (0 blocked tasks) |
| Infra error rate | ~11% (rate limits, self-recovers) |
| Tokens per tick | 35K-60K |

## Files

- `SKILL.md` — Main skill instructions
- `references/bitacora-template.md` — Template for the execution log
- `references/pipeline-instructions.md` — Template for subagent prompt
- `references/lessons-learned.md` — Real learnings from production runs

## License

MIT
