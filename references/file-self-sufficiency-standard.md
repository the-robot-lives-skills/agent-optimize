# File Self-Sufficiency Standard

The unit of agent work is a file. This standard defines the **self-sufficient edit
target** — a file an agent can edit correctly reading only the file plus its
`agent-context` header — and the rules that get a codebase there. The audit phase
grades against it; the apply phase repairs against it.

## Definition

A file is a **self-sufficient edit target** when an agent holding only the file body
and its header block can answer: what changes here, what must not break, and where to
look for everything else.

- **Rule:** every file reaches this state, or it is an audit finding.
- **Why:** neighbor-reads are the dominant context cost of an agent session; a file
  needing five other files read before a safe edit is a defect, not a style.
- **How to check:** run the § Self-sufficiency test checklist; each unchecked box = one finding.

## Budgets

Defaults. A repo overrides them via `config` (`.agent-optimize.yaml` at repo root);
where the repo already declares budgets, the repo's numbers win.

| Artifact | Target | Hard ceiling | Over ceiling ⇒ |
|---|---|---|---|
| Source file | ≤300 lines | >500 triggers inspection | concern test decides; split only if mixed-concern |
| Context header | ≤15 lines | 20 | trim to relationships, move detail to owning doc |
| Module README | ≤100 lines | 150 | extract to docs/ |
| Docs (per file) | repo's own budget | — | flag in audit |
| Function | single screen | ~60 lines | extract helper (advisory, not dogma) |

Ceilings justify themselves by measurement, not dogma: a 520-line file that passes the
concern test as single-concern may stay (record the justification in the register); a
340-line file that fails the concern test splits. The budget opens the question; the
concern test decides it.

**Override:** declare in `.agent-optimize.yaml` — `budgets: {source_file_target: 400,
source_file_ceiling: 700, header_max_lines: 15}` — read it before grading any file.
**How to check:** `wc -l` per file against the table; `git grep -l agent-context | wc -l`
for header presence; parse header blocks and count their lines for the header ceiling.

## Concern test

A file **mixes concerns** if it holds ≥2 of:

| Concern | Signals to grep |
|---|---|
| data model / schema | schema defs, migrations, ORM/Ecto models, table contracts |
| business policy | validation rules, pricing/state/eligibility logic, permission checks |
| I/O client | HTTP/RPC calls, queue produce/consume, external SDK use |
| event broadcasting | PubSub emit, domain-event publish, webhook fan-out |
| presentation | HTML/JSX/templates, view-facing serializers |

- **The question to ask:** "could this concern change for a reason the others didn't?"
  A payment client that changes when policy doesn't is a separate file.
- **Why:** agents edit per task; a task touches one concern; the other concerns' code
  in the same file is pure context cost plus edit risk.
- **How to check:** run the signal greps per file over budget; ≥2 hit rows **opens the question** — for EACH hit, record the reason it would change independently of the others (with evidence lines). If no independent change-reason exists for a hit, it is not a second concern: the file is single-concern and the justification is recorded in the register. Never issue a must-split verdict on an over-ceiling file from grep counts alone.

## Split strategy

1. **Extract cohesive modules** — each new file owns exactly ONE concern from the
   table above. *Why:* single-concern files pass the self-sufficiency test almost for
   free. *Check:* re-run the concern test on both sides of every cut.
2. **Keep the public API stable** — leave a re-export/alias shim at the old path for
   one PR/release cycle, then file a removal ticket for the shim. *Why:* callers and
   imports can't move atomically with the code; the shim keeps every intermediate
   commit compiling and green. *Check:* grep callers of the old name — all resolve to
   the shim until the removal ticket lands.
3. **Move tests with the code they test** — the test file for concern X travels to
   X's new file. *Why:* an orphaned test points at deleted code and mislocates every
   future failure. *Check:* test path mirrors the new source path (§ Organization
   rules, colocation).
4. **Split order = highest churn × size first** — rank candidates by
   `commits90d × LOC ÷ 1000` descending. *Why:* the file agents touch most, holding
   the most lines, costs the most per edit; fixing it pays rent immediately.
   *Check:* `git rev-list --count --since=90.days HEAD -- <file>` × `wc -l <file>` (no revision argument = exit 129; `HEAD` is required).

## Organization rules

| Rule | Why | How to check |
|---|---|---|
| One concern per file | the definition, enforced at rest | concern test passes on every file over budget |
| File name = the task/concept it supports | agents navigate by name; `orders_policy.ex` routes an edit, `helpers.ex` routes nothing | read the file list cold: does every name answer "what kind of change goes here?" |
| Colocation — schema next to its changeset, test next to its unit | an edit that must span two directory trees is hidden coupling | pair every source file with its test/schema neighbor by `ls`; count orphans |
| No grab-bag utils files | `utils`/`helpers`/`common` is where concerns go to hide — split by domain, not by type | `git grep -lE '(utils|helpers|common|misc)'` — each hit gets a split entry or a justified `owns:` list |

## Self-sufficiency test (the gate)

Ask: **"Could an agent correctly edit this file reading ONLY the file + its header
block?"** Every unchecked box fails the file.

- [ ] **Inputs/outputs declared** — header `purpose:` plus signatures state what the
      file consumes and produces without opening a neighbor. *Check:* read the header
      and the public signatures only; say the file's I/O aloud; anything unstated = gap.
- [ ] **Relationships pointed, not narrated** — `works-with:` gives a pointer per
      dependency and nothing more (see `inline-context-guide.md` § Rules).
      *Check:* any bullet that explains what the *other* file does internally ⇒ fail.
- [ ] **Magic constants named** — every tuned number (timeout, retry, threshold) is a
      named constant with a one-line rationale. *Check:* grep bare numerics inside
      calls; each must resolve to a named definition in this file or a pointed one.
- [ ] **Failure modes stated** — what this file does on downstream failure (raise /
      retry / degrade) is visible without reading the callee. *Check:* `invariants:`
      in the header or rescue/recovery blocks cover every external call listed in
      `works-with:`.

## Anti-patterns

| Pattern | Smell | Action |
|---|---|---|
| God context module | one module owns schema + policy + I/O + broadcast; every feature PR edits it | § Split strategy; grade A finding |
| Utils dumping ground | unrelated functions accumulated by type, not domain | split by domain — each function moves to the concern it serves |
| Summary comment duplicating a neighbor's code | prose describes another file's internals; silently rots on the first edit there | replace with a pointer; severity B if it stands (per `inline-context-guide.md` § Staleness contract) |
| Split by line count | cutting at line 300 mid-concern produces two half-files and zero gain | split only by the concern test; a single-concern file may exceed target with a recorded justification |
