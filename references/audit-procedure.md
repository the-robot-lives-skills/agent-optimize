# Audit Procedure (Phase 1)

Read-only. Grade the repo against `file-self-sufficiency-standard.md`, emit a scored
register; the register becomes the plan in phase 2. **No edits in this phase — not
one file, not one header.** Run it via read-only scouts; the coordinator scores.

Inputs: `repo_path` (required), `scope` (glob list, optional), `config` (path,
optional — read `.agent-optimize.yaml` budgets *before* grading anything).
Output: `<repo>/.tmp/agent-optimize/audit-YYYY-MM-DD.md`, shaped by
`../assets/audit-report-template.md`. `.tmp/` is never committed.

## Metrics

Compute each; record the number and the command output, never a vibe. **Canonical
execution:** run the bundled collector — `scripts/audit-metrics <repo> --format md`
(`--config` for budget/root overrides, `--scope` to narrow; `--format json` feeds
`scripts/score-compute`) — it is the tested source of truth for every command in this
file. Each metric's raw shell line lives in § Appendix (reference form for no-tool
environments; semantics identical). `<src>` = the
repo's **production source roots** (from its layout or `.agent-optimize.yaml`; test
trees are measured by M6 only — never in M1/M3 denominators).

### M1 — File size distribution

- **What:** LOC p90 over source files + top-10 offenders over budget.
- **How:** LOC p90 + top-10 offenders per § Appendix M1 — p90 = element at index `floor(0.9 × n)`, **0-based**, of the sorted list (pinned convention — show n in the report); offenders = rows over the ceiling from § Budgets (standard).
- **Dimension input (1):** a file is compliant when the concern test passes — ≤ target: clean by default; over target but ≤ ceiling: recorded single-concern justification required; over ceiling: inspection triggered, compliant only with the justification recorded. Size opens the question; concern decides. % compliant feeds § Scoring dimension 1.

### M2 — Concern-mix flags

- **What:** share of over-target files holding ≥2 concerns.
- **How:** apply the concern test (standard § Concern test) per candidate: run the five signal greps, record which concerns hit with evidence line numbers.
- **Dimension input (1, cont.):** a mixed-concern file is never compliant; M1 and M2 together yield the one dimension-1 percentage.

### M3 — Header-block coverage

- **What:** % source files carrying an `agent-context` header, and % of those within 15 lines.
- **How:** coverage ratio + per-header line counts per § Appendix M3. A header not carrying the canonical `agent-context` marker token counts **present-but-nonstandard** — a repair finding (align the marker), never absent.
- **Dimension input (2):** a file is compliant when its header is present, ≤15 lines, and all five fields are complete — a present-but-nonstandard marker counts toward **coverage** but NOT toward **compliance** (it is a repair finding); % compliant feeds § Scoring dimension 2.

### M4 — Pointer validity

- **What:** every pointer in every header resolves.
- **How:** extract `〚🔧:uuid〛` tokens from headers, `grep <token> .meta/pointers.yaml` per token; extract `path#symbol` pointers, `test -f` + symbol grep per pointer. Dangling pointers = findings with the header file as evidence.
- **Dimension input (3):** a header is compliant when every pointer resolves; dimension 3 also weighs coverage — % of a file's declared collaborators that carry headers themselves. Feeds § Scoring dimension 3.

### M5 — Doc staleness

- **What:** docs describing code that moved; docs pointing at files that no longer exist.
- **How:** per doc in the repo's doc map: newest commit time among the files it describes vs the doc's own (§ Appendix M5); then check every file path cited in the doc exists.
- **Dimension input (4):** a doc is compliant when within its declared budget AND fresher than the code it describes, or when its staleness is explicitly flagged in the doc itself; % compliant feeds § Scoring dimension 4.

### M6 — Test colocation

- **What:** every source file has its test at the mirrored path; count orphans both ways.
- **How:** colocation scan per § Appendix M6. **The mirror transform is framework-specific and MUST be adapted before its output is counted** (Elixir: `lib/x/y.ex` ⇄ `test/x/y_test.exs`; Next/TS: co-located `x.test.ts`; Python: `tests/test_x.py`) — verify it on one known-colocated pair first; a scan reporting 100% orphans is a broken transform, not a finding. Also flag tests whose source is gone.
- **Dimension input (5):** a unit is compliant when its test file sits at the mirrored path AND the scoped subset for it runs green standalone; if the subset cannot execute without edits (unvendored deps, missing config), record **non-executable**, score the unit non-compliant, and surface a boot-fix unit — never attempt edits to enable the run in this read-only phase; % feeds § Scoring dimension 5.

### M7 — Structure hygiene

- **What:** grab-bag files, type-named files, multi-concern filenames.
- **How:** grab-bag scan per § Appendix M7; read the file list and flag any name that doesn't answer "what kind of change lands here?" (§ Organization rules checks, standard).
- **Dimension input (6):** a file is compliant when it passes all three organization checks — one concern, not in a grab-bag, task-named; % feeds § Scoring dimension 6.

## Scoring

AGENT-READINESS SCORE — six dimensions, each scored 0 / 1 / 2 (2 = ≥95% compliant, 1 = 70–95% compliant, 0 = <70% or absent), half-steps (.5) allowed only when clearly between bands:
1. Size & concern-mix — weight 25% (source files within budget + passing the concern test)
2. Context headers — weight 20% (present, ≤15 lines, all fields complete)
3. Pointers — weight 15% (works-with claims resolve; coverage across collaborators)
4. Docs freshness — weight 20% (layout/schema/arch/threat/pointer docs within budget and fresher than code, or explicitly flagged)
5. Tests — weight 10% (colocation + scoped subset runnable)
6. Structure — weight 10% (one concern per file, no grab-bag utils, task-named files)
Score = Σ (dim ÷ 2 × weight) × 10, rounded to 1 decimal. Every published score MUST show its dimension table — an unscored-formula number is unfalsifiable and forbidden.

Metric → dimension mapping: M1 + M2 → dim 1 (one combined compliance %: files within
budget and passing the concern test); M3 → dim 2; M4 → dim 3; M5 → dim 4; M6 → dim 5;
M7 → dim 6. Report each dimension's % and band in the audit report so the arithmetic
is auditable — the template carries the table.

## Register — findings tiered by (churn × size × staleness)

Priority of a file = `commits90d × LOC ÷ 1000`, where
`commits90d = git rev-list --count --since=90.days HEAD -- <file>` (the previously documented `git log --since=90.days --format= -- <file> | wc -l` emits 0 lines for every file — never use it; and `rev-list` without a revision argument exits 129 — `HEAD` is required).
A doc-staleness hit (M5) or dangling header pointer (M4) on the file escalates it one tier.

| Tier | Threshold | Meaning |
|---|---|---|
| A | ≥ 3.0 · over-ceiling + concern-test-fail + >10 commits/90d · **or** over-ceiling + concern-test-fail + an every-agent-pays signal (no `agent-context` header, or a doc/pointer routes agents here — survives squashed history) | agents pay this defect every session — fix first |
| B | 1.0 – 2.9, or wrong/dangling header (staleness contract) | fix this pass |
| C | < 1.0 | park; batch only if apply already visits the area |

**Floor:** a file over the hard ceiling that fails the concern test is **minimum tier B regardless of churn** — fresh, squashed, or truncated history must not hide a structural defect the concern test already proved.

**Order of application (pinned):** compute the formula tier → apply the Floor (a lower bound, never a cap) → apply the M4/M5 escalation to the tier as it then stands. **Docs-tier rule:** a doc with an M5 hit is minimum tier B — LOC never enters a doc finding's priority (the formula is a source-file metric); the source of escalations does not park at C below its victims.

One row per finding — fields exactly:

| field | content |
|---|---|
| file | path (scope-relative) |
| metric evidence | the numbers: LOC, churn, concerns hit, missing header, dangling pointers |
| suggested action | split / header-add / pointer-fix / doc-refresh, per the standard |
| est. effort | S = ≤1 commit · M = ≤4 commits · L = >4 (each commit = one unit in the plan) |

## Output

Write the report into the `../assets/audit-report-template.md` shape: header (repo,
date, mode, score) → metric table → **dimension table (required — the score without it
is forbidden)** → A/B/C register → recommendation summary. Then
stop; phasing into planning is the user's call (mode `plan`/`full` continues — see
`apply-procedure.md` § Plan format).

**Re-audit (phase 5) is this file, run again.** Same commands, same weights, same
scout brief; report before → after. A score that didn't move after applied units is
a finding about the units, not the repo.

## Appendix — reference commands (no-tool environments)

The bundled `scripts/audit-metrics` implements these (canonical execution — see §
Metrics); semantics identical. **Verify gate:** every command here was fixture-tested
at landing; any doc patch that touches a command MUST test-run it against a real repo
before landing — two documented commands have shipped broken-as-written (a `git log
--format=` form emitting 0 lines; a `rev-list` form exiting 129), both caught by
execution, not by reading.

- **M1** `find <src> -type f \( -name '*.ex' -o -name '*.ts' -o -name '*.py' -o -name '*.go' \) | xargs wc -l | sort -n`
- **M3** `git grep -liE 'agent[-_ ]?context' -- <src> | wc -l` (per header: count marker-to-close lines, flag >15)
- **M5** `git log -1 --format=%ct -- <area>` vs `git log -1 --format=%ct -- <doc>`; cited paths: `test -f` each
- **M6** Elixir default: `for f in $(git ls-files lib); do t="${f/lib\//test/}"; t="${t%.ex}_test.exs"; test -f "$t" || echo "$f"; done` (adapt per M6 How before counting)
- **M7** `git grep -lE '(utils|helpers|common|misc)' -- <src>`
