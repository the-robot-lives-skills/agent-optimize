# Agent-Readiness Audit — 〈repo name〉

Fillable template; procedure and grade definitions: `../references/audit-procedure.md`.
Write finished reports to `〈repo〉/.tmp/agent-optimize/audit-〈YYYY-MM-DD〉.md` — never
committed. Delete angle-bracket guidance lines when filling.

## Header

- **Repo:** 〈/abs/path/to/repo〉
- **Date:** 〈YYYY-MM-DD〉
- **Mode:** 〈audit | plan | apply | docs | full〉
- **Scope:** 〈all | glob list〉
- **Config overrides:** 〈none | .agent-optimize.yaml — effective budgets〉
- **Agent-readiness score:** 〈X.X〉 / 10 — dimension table required below 〈(before: 〈X.X〉 / 10 — re-audits only)〉

## Metrics

Raw evidence first; dimensions below consume it.

| Metric | Value 〈command output summary〉 | Feeds |
|---|---|---|
| M1 file size | p90 〈ln〉; over-ceiling 〈n〉 files | dim 1 |
| M2 concern mix | 〈n of m〉 over-target files mixed (evidence lines) | dim 1 |
| M3 header coverage | 〈x%〉 present / 〈y%〉 ≤15 ln / 〈z%〉 all fields | dim 2 |
| M4 pointer validity | 〈x%〉 resolve; collaborator-header coverage 〈y%〉 | dim 3 |
| M5 doc staleness | 〈n〉 stale-or-dangling of 〈m〉 docs | dim 4 |
| M6 test colocation | 〈x%〉 colocated; scoped subsets runnable 〈y%〉 | dim 5 |
| M7 structure hygiene | 〈n〉 grab-bag/mis-named/mixed-concern files | dim 6 |

## Score — dimension table (required; a score without this table is forbidden)

Bands: 2 = ≥95% compliant · 1 = 70–95% · 0 = <70% or absent; .5 only between bands.
Contribution = dim ÷ 2 × weight × 10.

| # | Dimension | % compliant | Score 0–2 | Weight | Contribution |
|---|---|---|---|---|---|
| 1 | Size & concern-mix | 〈x%〉 | 〈g〉 | 25% | 〈c〉 |
| 2 | Context headers | 〈x%〉 | 〈g〉 | 20% | 〈c〉 |
| 3 | Pointers | 〈x%〉 | 〈g〉 | 15% | 〈c〉 |
| 4 | Docs freshness | 〈x%〉 | 〈g〉 | 20% | 〈c〉 |
| 5 | Tests | 〈x%〉 | 〈g〉 | 10% | 〈c〉 |
| 6 | Structure | 〈x%〉 | 〈g〉 | 10% | 〈c〉 |

**Agent-readiness score = Σ contributions = 〈X.X〉 / 10** (1 decimal).

## Register

Priority = `commits90d × LOC ÷ 1000`; staleness or dangling pointer escalates one tier
(definitions in the procedure).

### A findings — fix first

| File | Metric evidence | Suggested action | Est. effort |
|---|---|---|---|
| lib/orders/orders.ex | 640 ln (ceiling 500), 41 commits/90d ⇒ priority 27.4; concerns hit: schema (L12), policy (L140), I/O client (L388), event broadcast (L501); no header | split → Orders.Schema / .Policy / .Client / .Events with alias shims + moved tests; add headers per new file | M — 4 units |

### B findings — fix this pass

| File | Metric evidence | Suggested action | Est. effort |
|---|---|---|---|
| 〈path〉 | 〈LOC/churn/missing-or-stale header (refreshed 〈date〉 vs file commit 〈date〉)/dangling pointer〉 | 〈header-add / pointer-fix / doc-refresh〉 | 〈S/M/L〉 |

### C findings — parked

| File | Metric evidence | Suggested action | Est. effort |
|---|---|---|---|
| 〈path〉 | 〈evidence〉 | 〈action〉 | 〈S/M/L〉 |

## Recommendation summary

〈3–5 lines: the top three costs the register imposes on an agent session; the expected
score after applying A + B units, stated per dimension ("M3 80% ⇒ 0%…"); explicit
non-goals — what this pass will NOT touch and why (posture, ownership, out-of-scope
areas).〉

## Handoff

- Plan expansion: `apply-procedure.md` § Plan format (A → B, C stays parked).
- Noizu repos only: doc-refresh lane after apply — `noizu-overlay.md`.
- 〈Deep single-function rework → refactoring-engineer · STRIDE depth →
  threat-modeler.〉 〈Delete this line if nothing hands off.〉
