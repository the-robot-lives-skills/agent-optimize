# Apply Procedure (Phases 2–3)

Phase 2 turns the audit register into a commit-shaped plan; phase 3 executes the plan
unit by unit under test gates. Nothing in this file runs without the user gate below.
Split and organization rules while editing: `file-self-sufficiency-standard.md`
(§ Budgets, § Concern test, § Split strategy, § Organization rules). Header rules:
`inline-context-guide.md`.

## Plan format (phase 2)

Expand register entries top-down (A before B; C stays parked) into **units**. One unit
= one file changed = one commit. Write the plan to
`<repo>/.tmp/agent-optimize/plan-YYYY-MM-DD.md` (never committed) with these fields
per unit:

| field | content |
|---|---|
| unit id | `U1`, `U2`, … monotonic, never reused |
| tier | source finding's A/B/C |
| target file | the file being split/reorganized/headed |
| files touched | every path the unit edits, listed now — not discovered mid-commit |
| files created | new single-concern modules born of the split |
| shim strategy | alias/re-export at the old path + the removal ticket (standard § Split strategy, rule 2) |
| test set | the scoped commands run before and after (not the suite) |
| rollback | `git revert <commit>` — single-commit by construction |
| status | `planned` → `approved` → `done` / `[blocked]` |

Order units by tier, then by user pain (churn × size from the register). Units that
touch the same file merge into one unit or get sequenced with an explicit dependency —
never two `approved` units on one path.

## User gate (before the first apply step)

Present the plan: unit count, order, effort per unit, total touched paths. Get
**explicit approval** — the skill NEVER applies without plan approval, and "make it
better" is not approval.

- Approval covers exactly the listed units. New findings mid-apply go into the plan as
  new units (`planned`) and wait for the next gate — they are not free passes.
- Scope ambiguous at the gate ⇒ deliver the audit + plan and stop (audit-only output).
- Gate answered "no" or unanswered ⇒ end of run; the plan file is the handoff.

## Per-unit loop (phase 3)

1. Re-read the target file; confirm the register's evidence still holds (code moves
   between audit and apply; a stale unit goes back to `planned`, it does not execute).
2. Split / reorganize per the standard — budgets "see file-self-sufficiency-standard.md
   § Budgets"; every new file owns one concern; public API stable via shims.
3. Add or update the `agent-context` header in every touched file (≤15 lines, pointers
   not narration — `../assets/file-context-block-template.md`). New files get their
   header **in the same commit** as their code.
4. Run the unit's scoped test subset **before** the edit — the baseline. Catches
   pre-existing red so you never attribute it to yourself.
5. Make the edit; re-run the same subset **after**. Scoped = tests colocated with the
   touched paths (framework's mirror convention). Never run exhaustive suites per unit —
   velocity mode; the full suite is a phase-5 verify concern, not a per-gate one.
6. Commit with an explicit pathspec only:
   `git commit -- <touched> <created> <moved-tests>` —
   message: `refactor(<area>): <unit goal> [agent-optimize U<n>]`.
   New (untracked) files must be registered first — `git add <created>`, individually,
   never a blanket add; the commit itself stays pathspec-bound, and step 7's stat check
   catches any sweep.
7. Verify the commit: `git show --stat HEAD` lists exactly `files touched + created`.
   Anything else in the stat ⇒ reset and re-commit before proceeding.
8. Flip status to `done` in the plan; next unit.

Hard rules: one unit per commit · never split unrelated concerns in one commit · never
bundle two units because "they share a test run" · deleting any code (including shim
removal) requires its own gated unit — never silent.

## Failure handling

| failure | action |
|---|---|
| tests red **after** the edit | revert the unit's commit; mark unit `[blocked]` in the plan with the failing output as evidence; continue to next unit or stop per user's stated preference |
| tests red **before** the edit (baseline broken) | stop; report — the repo arrived broken at this path; fixing it is a new unit, not a fold-in |
| scoped gate **cannot start** (env/boot gap — deps unvendored, config missing) | non-executable ≠ red. Proceed only on an explicit per-unit user waiver naming the unit; record `NON-EXECUTABLE` (never "done green") in the commit body + plan status; run the structural-verification fallback — compile if possible, else grep-level assertions: every moved function exists in its new file, every shim `defdelegate`/alias resolves to a created module, tests moved with their concern, headers landed in the same commit — and open a boot-fix unit |
| split reveals hidden coupling (the second concern won't detach) | shrink the unit to the concern that does detach; re-plan the remainder as a new unit; do not force it |
| user interrupts mid-loop | whatever passed its gate is committed; park the rest in the plan and end |
| a reverted `[blocked]` unit recurs | escalate to the user at the next gate — repeat blocks mean the plan, not the code, is wrong |

## Monorepo / shared-checkout warning

> ⚠️ **The index is shared.** In a monorepo root or any checkout used by concurrent
> workstreams, `git add <paths>` + bare `git commit` commits **everything anyone has
> staged** — the sweep is silent and history still looks fine. Always
> `git commit -- <explicit paths>`; assert `git show --stat HEAD` before any push;
> never push on a stat mismatch. Never `git stash` (it steals others' staged work).
> Repo policy outranks this file: where a repo forbids branches/worktrees (Noizu
> monorepo root works on `main`), follow the repo — in Noizu repos the binding variant
> is spelled out in `noizu-overlay.md`.
