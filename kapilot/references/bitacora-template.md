# Bitácora Template

Use this as the base structure for BITACORA.md. Customize per project.

---

```markdown
# BITÁCORA — {{PROJECT_NAME}} Pipeline
<!-- Leído y actualizado por el subagente cada tick -->
<!-- NO editar manualmente mientras el pipeline está activo -->

## Estado Global

| Campo | Valor |
|---|---|
| **Fase actual** | {{PHASE_NUMBER}} — {{PHASE_NAME}} |
| **Tarea actual** | {{TASK_ID}} |
| **Estado** | 🟡 PENDING |
| **Inicio pipeline** | {{TIMESTAMP}} |
| **Último tick** | — |
| **Tareas completadas** | 0 / {{TOTAL_TASKS}} |
| **Errores consecutivos** | 0 |
| **Alertas enviadas** | 0 |

## Repo

- **URL:** {{REPO_URL}}
- **Local:** {{LOCAL_PATH}}
- **Branch:** main
- **Push automático:** SÍ

---

## FASE {{N}} — {{PHASE_NAME}} (~{{LOC}} LOC, {{N_TASKS}} tareas)

### {{TASK_ID}}: {{TASK_NAME}}
- **Estado:** 🟡 PENDING
- **Descripción:** {{WHAT_TO_BUILD}}
- **Archivos a crear:**
  - `{{path/to/file1}}`
  - `{{path/to/file2}}`
- **LOC estimado:** ~{{LOC}}
- **Referencia:** {{PLAN_SECTION_REF}}
- **Criterios de review:**
  - R1: {{CORRECTNESS_CHECKS}}
  - R2: {{ADVERSARIAL_CHECKS}}
- **Commit:** `{{conventional_commit_message}}`
- **Historial:**

<!-- Repeat for each task -->

---

## Historial de Ticks

| # | Timestamp | Tarea | Acción | Resultado | Notas |
|---|---|---|---|---|---|
```

---

## Estado Icons

- ⏳ WAITING — not yet reachable (depends on prior tasks)
- 🟡 PENDING — next up, ready to start
- 🔵 EXECUTING — code being written
- 🔍 REVIEW_1 — correctness review in progress
- 🔍 REVIEW_2 — adversarial review in progress
- 🟢 DONE — completed, committed, pushed
- 🔴 BLOCKED — failed 3x, needs human intervention

## Task Sizing Guidelines (Updated from real data — Kapi POS, Mar 2026)

| Size | Files | LOC | Ticks (real) | Notes |
|---|---|---|---|---|
| Tiny (scaffold/config) | 3-8 | <200 | 1 | EXECUTE+R1+R2 in single tick; skip R2 if pure config |
| Small (wrapper/hook) | 3-5 | 200-500 | 1 | Combined steps work well |
| Medium (CRUD module) | 5-10 | 500-1200 | 1-2 | Most Phase 1 tasks land here |
| Large (UI + API module) | 10-15 | 1200-1500 | 2 | Cart+Payment, PromotionEngine |
| Too large (SPLIT!) | >15 | >1500 | — | Always split before starting |

**Key insight:** The original "minimum 3 ticks" estimate was 3x too conservative. Sonnet routinely completes medium tasks in 1 tick when instructions are clear.

## Review Criteria Patterns

### R1 — Correctness (use as starting point, customize per stack)
- Types correct (no `any`, no unnecessary casts)
- Imports resolve (no broken paths)
- Consistent naming conventions
- Error handling at every boundary
- No hardcoded secrets/URLs (env vars)
- JSDoc/comments on public exports
- Tests pass (if applicable)

### R2 — Adversarial (use as starting point, customize per stack)
- Empty/null/undefined inputs handled
- External service failures handled (DB down, API timeout)
- Large dataset performance (1K, 10K, 100K rows)
- Injection attacks (SQL, XSS, command injection)
- Memory leaks (uncleaned listeners, intervals, streams)
- Race conditions (async without await, concurrent mutations)
- Consistency with existing codebase and plan
- Edge cases specific to the domain
