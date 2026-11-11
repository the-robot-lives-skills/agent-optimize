# Agent Optimize — Project Tracker

**Repo:** {repo_path} · **Mode:** {audit|plan|apply|docs|full} · **Started:** {YYYY-MM-DD} · **Plan:** {.tmp/agent-optimize/plan-YYYY-MM-DD.md} · **Audit:** {.tmp/agent-optimize/audit-YYYY-MM-DD.md}

## Phase Tracker

| Phase | Name | Owner | Status | Artifact link |
|---|---|---|---|---|
| 0 | Triage | lead | done / in-progress / pending | test command: `{mix test --only unit}`; git state: clean |
| 1 | Audit | scouts (read-only) | done | `.tmp/agent-optimize/audit-2026-11-11.md` — score {X.X}/10 |
| 2 | Plan | lead | done | `.tmp/agent-optimize/plan-2026-11-11.md` — {N} units |
| — | USER GATE | user | approved {YYYY-MM-DD} / waiting / declined | — |
| 3 | Apply | coders, one unit at a time | in-progress | per-unit rows below |
| 4 | Docs | lead | pending | refreshed: {docs list / npl-update order run} |
| 5 | Verify | scouts (re-audit) | pending | score line below |

## Per-Unit Apply Log

Unit id = plan entry. Status: `pending → applied / [blocked: reason]`.

| Unit | File(s) | Action | Split | Header | Tests | Commit | Docs touched | Status |
|---|---|---|---|---|---|---|---|---|
| U1 | lib/orders/orders.ex → schema.ex, policy.ex | split + shims | ✓ | ✓ | ✓ pass ({sha}) | `{sha}` pathspec 2 files | PROJ-LAYOUT bullet | applied |
| U2 | {file} | {split/header/relocate} | ☐ | ☐ | ☐ | — | ☐ | pending |

**Per-unit checklist (every box before the commit counts as done):**
- [ ] split/reorganize per file-self-sufficiency standard (one concern per new file)
- [ ] `agent-context` header added/updated in every touched file (≤15 lines, fields complete)
- [ ] scoped tests run BEFORE and AFTER — passing recorded with commit sha
- [ ] pathspec commit made: `git commit -- <this unit's paths>`; `git show --stat HEAD` = intended paths only
- [ ] docs implications noted for phase 4 (layout/schema rows affected)

## Park List — `[blocked]` units

| Unit | Blocked since | Reason | Unblock condition |
|---|---|---|---|
| {U3} | {YYYY-MM-DD} | {red tests after split — reverted {sha}} | {needs owner call on shim removal} |

## Re-Audit Score Line (phase 5)

| Metric | Before | After | Δ |
|---|---|---|---|
| Agent-readiness score (/10) | {3.1} | {7.8} | {+4.7} |

Residual findings parked in the plan: {N} B / {M} C · Next pass recommended: {yes/no, scope}
