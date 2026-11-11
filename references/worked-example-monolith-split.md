# Worked Example — splitting the Orders god-file, end to end

All names are fictional (`orders-service`, module paths below). The example shows
every phase in order; substitute your repo's test command and doc layout.
Modes exercised: full pass (phases 0–5) on one repo with one flagship A-finding.

## Setup (fictional)

`orders-service` — Elixir/Phoenix app. One context module,
`lib/orders/orders.ex`, **640 lines**, four mixed concerns: Ecto schemas,
refund/status policy, a payments HTTP client, and PubSub broadcast.
Tests: `test/orders/orders_test.exs` (700 lines). Ten seeded defects the audit
should catch:

1. 640-line file mixing schema + policy + I/O client + event broadcast (fails the concern test 4-deep).
2. `@moduledoc false` — an editing agent gets zero declared context.
3. Undocumented coupling: `Billing.Worker` and `OrdersWeb.Resolver` reach into it; nothing in the file says so.
4. Magic constants inlined at call sites (`"card_declined"`, backoff `1_000`, a webhook-secret env read inside a function body).
5. Schema structs passed straight into the HTTP client payload — persistence detail leaks over the wire.
6. `Phoenix.PubSub.broadcast` called **inside** the `Repo.transaction` — events fire for rolled-back orders.
7. Test file is one 700-line block: no scoped subset is runnable per concern.
8. Doc drift: `PROJ-LAYOUT.md` still shows the pre-fields tree; `PROJ-SCHEMA.md` predates the `payments.provider` column.
9. Refund rules duplicated between `refund/2` and nightly `reconcile/1`, already diverging by one clause.
10. To answer "add a retry to the gateway call," an agent must read the whole 640 lines — the textbook context explosion.

**Gate (phase 0):** inputs resolved — `repo_path=~/work/orders-service`,
`mode=full`, test command `mix test` known from `.github/workflows/ci.yml`,
git state clean enough to commit per file.

## 1. Audit (phase 1) — read-only

Cheap commands, no edits: `wc -l`, `git log --since=90.days --name-only` (churn),
import/alias grep, doc mtime vs code mtime. Excerpt of the scored register
(`.tmp/agent-optimize/audit-2026-11-11.md`):

| Metric | Value | Evidence |
|---|---|---|
| Source LOC p90 | 388 | `find lib -name '*.ex' | xargs wc -l` |
| Files >500 (must-split) | 1 | `lib/orders/orders.ex` = 640 ln, 92 commits/90d (top churn) |
| Header-block presence | 8% | 11 of 134 `.ex` files with a usable `@moduledoc` |
| Concern-mix flags | 4 | orders.ex alone trips ≥2 of the five concerns |
| Test colocation | partial | tests mirror `lib/` except the 700-ln `orders_test.exs` |
| Doc staleness | 3 docs | layout/schema mtimes trail code by weeks |

**Agent-readiness score: 3.1/10.** Findings tiered A/B/C by churn × size × staleness:

- **A-001** `lib/orders/orders.ex` — 640 ln, top churn, no header, 4 concerns,
  transaction-internal broadcast. Action: split (this plan, units 1–4). Est. 4 commits.
- **A-002** `test/orders/orders_test.exs` — 700 ln unscopeable. Action: move with
  the code it tests (folded into units 1–4).
- **B-014** `lib/orders_web/resolver.ex` — 460 ln, borderline mixed. Parked.
- **B-021** header absence repo-wide — seed headers during apply; sweep later.

**Gate met:** register + score written under `.tmp/agent-optimize/`; nothing edited.

## 2. Plan (phase 2) — commit-shaped units, then the user gate

Four units per the split strategy (one concern per file, API stable via one shimming
facade). Every unit: files touched, new files, shim, test set, rollback = revert
commit. Written to `.tmp/agent-optimize/plan-2026-11-11.md`.

| Unit | Splits out | New file | Shim (drop after 1 release) | Tests moved/run | Est. |
|---|---|---|---|---|---|
| U1 | Ecto schemas + changesets | `lib/orders/schema.ex` (`Orders.Schema`) | `Orders` aliases + `defdelegate` for changesets | new `test/orders/schema_test.exs` (carved from orders_test) | ~1h |
| U2 | Business policy (status/refund rules) | `lib/orders/policy.ex` (`Orders.Policy`) | `refund/2`, `transition/3` delegates | `test/orders/policy_test.exs` | ~1.5h |
| U3 | Payments HTTP client | `lib/orders/client.ex` (`Orders.Client`) | `charge/1`, `refund_via_gateway/1` delegates | `test/orders/client_test.exs` (Bypass stubs) | ~1h |
| U4 | PubSub broadcast | `lib/orders/events.ex` (`Orders.Events`) | `broadcast_*` delegates; moved **outside** the transaction | `test/orders/events_test.exs` | ~0.5h |

Facade `Orders` keeps every public entry point working (callers unchanged); shim
removal ticket `OPS-7` filed in the plan, not executed here.

**Gate met:** plan presented to the user; explicit approval captured before the
first apply step. (The skill never applies without this.)

## 3. Apply (phase 3) — unit 1 in full, then loop

**U1 split.** Move `Order`, `OrderLine`, `Payment` schemas + changesets into
`Orders.Schema` (`lib/orders/schema.ex`). `Orders` gains
`alias Orders.Schema`, delegates changeset entry points. `Order` structs still
work for every caller — module attribute `@primary_key` etc. move verbatim, no
semantic change. Diff summary: `schema.ex` +148 / `orders.ex` −146 / facade +7.

**Header.** Written into `Orders.Schema`'s `@moduledoc` — same shape as the
context-block template's Elixir flavor (fields `purpose`, `owns`, `works-with`,
`invariants`, `refreshed`; ≤15 lines; relationships pointed, never narrated):

```elixir
defmodule Orders.Schema do
  @moduledoc """
  agent-context
  purpose: Ecto schemas + changesets for orders, line items, payments
  owns: Order/OrderLine/Payment schemas, changeset validation rules, status enum
  works-with:
    - lib/orders/policy.ex#Orders.Policy — only legal caller of status changesets
    - lib/orders/repo.ex#Orders.Repo — persists these schemas
    - lib/orders_web/resolver.ex#OrdersWeb.Resolver — reads structs for GraphQL
  invariants: status transitions only via Orders.Policy; no I/O, no PubSub here
  refreshed: 2026-11-12 audit-2026-11-11
  """
```

10 header lines; `works-with` points at paths+symbols, and each neighbor's own
header carries its side of the relationship.

**Scoped tests (fast subset, never the full suite):**

```bash
mix test test/orders/schema_test.exs test/orders/facade_smoke_test.exs
# 34 tests, 0 failures
```

**Pathspec commit** (shared index elsewhere — explicit paths only):

```bash
git commit -- lib/orders/schema.ex lib/orders/orders.ex \
  test/orders/schema_test.exs test/orders/orders_test.exs -m \
"refactor(orders): extract schemas to Orders.Schema (split A-001 U1)

Moves Order/OrderLine/Payment + changesets out of the 640-line Orders
facade; facade delegates, public API unchanged. Adds agent-context
header. Test subset green pre-commit; rollback = revert this commit."
```

**Units 2–4, narrated briefly.** Each unit ran the identical loop: move → header →
scoped `mix test` green → own pathspec commit — 4 commits total, each revertable
alone. Per-unit notes:

- **U2** moves the policy; the duplicated refund rule lands once in
  `Orders.Policy.refund_rules/1` with both call paths pointing at it (defect 9 retired).
- **U3** moves the client; the struct-to-wire leakage (defect 5) is fixed with an
  explicit payload map built from schema fields; backoff and `"card_declined"`
  become named module attributes.
- **U4** moves broadcast calls out of `Repo.transaction` into post-commit hooks
  (defect 6).

**Gate met (per unit):** tests green before commit, one file-set per commit, no
bulk rewrite; U2–U4 followed the identical loop. Had any subset gone red: revert
that unit's commit, mark `[blocked]` in the plan, continue/stop per user.

## 4. Docs phase

Generic repo: regenerate layout/schema notes where the tree changed. Here the repo
is Noizu-styled (overlay lane ran), order fixed by data flow:

```
/npl-update-layout-doc → /npl-update-schema-doc → /npl-update-arch-doc
→ /npl-update-threat-model → /npl-update-doc-pointers
```

`PROJ-LAYOUT.md` diff bullet: `lib/orders/` listing gains `schema.ex`, `policy.ex`,
`client.ex`, `events.ex`; the "single context module" note removed.
`PROJ-SCHEMA.md` picks up `payments.provider`. `/npl-update-doc-pointers` ran
**last** — after headers landed — minting one 📦 token per new module so the
`works-with` lines upgrade to `〚🔧:uuid〛` form, registry written via CLI only.

**Gate met:** all five lanes complete; no doc older than the tree it describes.

## 5. Verify (phase 5) — re-audit

Same cheap commands as phase 1, scored against the same register:

- `orders.ex` now 96 lines (facade + delegates); 4 new files each ≤150.
- Header presence 8% → ~76% (5 targeted files + the repo-wide seed sweep, B-021).
- Test file `orders_test.exs` split 1:1 with the code; every concern now has a
  scoped subset.
- Spot-check the self-sufficiency gate: "add a retry to the gateway call" →
  answerable reading `lib/orders/client.ex` + its header alone (was defect 10).

Computed on the pinned formula — six dimensions, each 0/1/2 (half-steps only when
clearly between bands), score = Σ (dim ÷ 2 × weight) × 10:

| Dimension | Weight | Before | After | Before pts | After pts |
|---|---|---|---|---|---|
| Size & concern-mix | 25% | 1 (must-split gone; p90 388 stays) | 1.5 | 1.25 | 1.88 |
| Context headers | 20% | 0 (8% presence) | 1 (70–95%) | 0.00 | 1.00 |
| Pointers | 15% | 0.5 (path refs only) | 1.5 (registry live in `lib/orders`) | 0.38 | 1.13 |
| Docs freshness | 20% | 0.5 (3 of 5 lanes drifted) | 2 (all refreshed) | 0.50 | 2.00 |
| Tests | 10% | 1 (one 700-ln block) | 2 (scoped subsets everywhere) | 0.50 | 1.00 |
| Structure | 10% | 1 (one grab-bag left) | 1.5 | 0.50 | 0.75 |
| **Total /10** | | **3.1** | **7.8** | | |

**Agent-readiness: 3.1 → 7.8/10** (gap to 10 = remaining B-findings, parked).

Parked as B-findings for the next pass: `orders_web/resolver.ex` (460 ln),
`reconcile/1` still in the facade pending a policy call, repo-wide header seeding.

**Gate met:** re-audit score written to the register; deltas vs the plan claimed
and verified, no "done" without the check.

## Lessons learned

- The self-sufficiency question caught defect 5 during U3: pointing the client's
  header at `Orders.Schema` made "we ship raw structs over HTTP" visible in one
  read — it had been invisible at 640 lines.
- Ordering pointers last was load-bearing: tokens minted before U4 moved the
  broadcast calls would have pointed at anchors that then shifted.
- The shim facade kept every unit revertable in isolation — no unit depended on
  its successor compiling, because the facade API never broke.
- Test-carving (A-002) is what made scoped gates possible; without it "run the
  fast subset" is advice you cannot follow.
