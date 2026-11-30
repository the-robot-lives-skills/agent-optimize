# Noizu Overlay — doc-refresh lane and house safety rules

**When to load this file:** the working repo is a Noizu portfolio repo. Detect via
either signal: `CLAUDE.md` mentions `the-robot-lives` / `trl-infra`, or
`docs/SUBS.md` exists. Non-Noizu repos ⇒ stay on the portable core; everything here
is an advisory overlay, never a hard dependency (ADR-2: the skill must function with
zero Noizu tooling).

## Doc-refresh lane = five slash commands

The five `/npl-update-*` are **slash commands, not skills** — files at
`Projects/commands/<name>.md`, symlinked into `~/.claude/commands/`. They have no
YAML frontmatter (they predate the commands-repo convention). Invoke them as slash
commands in agent-eligible phases; never try to load them as skills. Handoff is
advisory: if a command is unavailable, run the generic docs phase from
apply/audit procedures instead.

| Command | Reads | Writes | Budget |
|---|---|---|---|
| `/npl-update-layout-doc` | repo tree, module dirs | `docs/PROJ-LAYOUT.md` + `.summary.md` + `docs/layout/*` | PROJ-LAYOUT.md <150 lines; `docs/layout/*.md` <100 |
| `/npl-update-schema-doc` | migrations + PROJ-LAYOUT.md first | `docs/PROJ-SCHEMA.md` + `.summary.md` + `docs/schema/*` | PROJ-SCHEMA.md <500 lines; `docs/schema/*.md` <200 |
| `/npl-update-arch-doc` | code + layout/schema context | `docs/PROJ-ARCH.md` + `.summary.md` + `docs/arch/*` | PROJ-ARCH.md <300 lines; `docs/arch/*.md` <200 |
| `/npl-update-threat-model` | PROJ-ARCH.md + PROJ-LAYOUT.md | `docs/THREAT-MODEL.md` + `.summary.md` + `docs/threats/*` | THREAT-MODEL.md <300 lines; STRIDE register with stable `T-xxx` IDs |
| `/npl-update-doc-pointers` | flagged source loci + header blocks | `@moduledoc`/`@doc` markers + `.meta/pointers.yaml` | pointers last, after header blocks land |

## Invocation order after the apply phase

1. `/npl-update-layout-doc` — layout grounds everything else.
2. `/npl-update-schema-doc` — runs after layout; it reads `PROJ-LAYOUT.md` first.
3. `/npl-update-arch-doc`
4. `/npl-update-threat-model` — reads arch + layout.
5. `/npl-update-doc-pointers` — **last**, after header blocks land, so tokens point
   at final anchors.

Rationale: each step's inputs include the previous step's outputs; running them out
of order makes the later command regenerate against stale predecessors.

## `.sem.md` digests

House docs carry `.summary.md` / `.sem.md` companions. Agents should read digests,
not whole docs: `semtext focus <file> --purpose "<task>"`. Summaries are kept in
sync by the five commands (each maintains `<DOC>.md` + `<DOC>.summary.md` +
`docs/<area>/*.md`) — do not hand-edit summaries to fake freshness; the refresh
commands regenerate them, matching the "pointers over prose" philosophy.

## Inline headers in Noizu repos

Header blocks follow the standard; the pointer form upgrades to tier 1:

- **Doc-pointer token `〚🔧:uuid〛` is the `works-with` pointer form** wherever a
  `.meta/pointers.yaml` registry exists. Same syntax as the inline-context guide;
  tokens are 4-char hieroglyphic UUIDv5 values.
- Marker emoji map (source marker → canonical kind when stored):
  📁 file · 📦 module · 🔌 interface · 🧩 component · 🔧 function · 🔀 logic · 📐 diagram.
- Elixir markers sit **inside** `@moduledoc`/`@doc`, never a bare `#` comment above
  `defmodule`; `#` comments only for private loci.
- Registry discipline: **each git repo owns its own `.meta/pointers.yaml`** (the
  monorepo root for root-level files; each submodule its own folder). The registry
  is written **via CLI/MCP only, never hand-edited** — hand edits desync the
  `build --check` reconciliation.
- Pointers minted/updated after headers land ⇒ `/npl-update-doc-pointers` in the
  ordering above, or the doc-pointers CLI/MCP directly.

## Safety rules (verbatim, binding)

Inherited from the monorepo `CLAUDE.md`; they override anything in the portable
core when the repo is Noizu:

- **Monorepo root (`trl-infra`): work on `main`.** Pathspec commits only
  (`git commit -- <explicit paths>`; shared index — never `git add` + bare
  `commit`). **Never** `git worktree add`, feature-branch, or fork the monorepo;
  no PRs off `main` there.
- **Portfolio submodules: work on `develop`.** Worktrees ARE required/allowed,
  at `<repo>/.claude/worktrees/<name>/` only, created from the repo's own `.git`
  based on `develop`. Code/config/templates go through feature PRs → `develop`;
  markdown-only changes may commit straight to `develop` with a pathspec.
- **HARD RULE — out of scope: `jass`, `gnp`, `lacrosse`.** Do NOT touch
  `terraform/kubernetes/platform/lacrosse/**`,
  `terraform/kubernetes/apps/init/jass-site.tf`, `argocd/apps/jass.yaml`,
  gnp/lacrosse Portfolio docs, or the **`gnp` EKS kube context — not even
  read-only `get`/`describe`** (only in-scope context: `noizu`). Sweeps too:
  never let a `terragrunt run --all` plan pull in lacrosse; scope to the asked
  stack. Never "fix" an unrelated clusterwide problem by reaching into these.
  An in-scope need to change something there ⇒ stop and ask the user first.
- **`.tmp/` is never committed** — including this skill's reports at
  `<repo>/.tmp/agent-optimize/`.
- Never print secret values; `dc`/Infisical reads go through secrets-mcp.

## When to hand off instead

- Deep STRIDE analysis of one service (beyond the docs sweep) ⇒ **threat-modeler**
  skill (we sweep/register; it models).
- Elixir-specific depth mid-split (macros, OTP boundaries, changesets) ⇒
  **elixir-engineer** skill.
- The five commands stay advisory: nothing in the apply loop waits on them; the
  verify phase re-audits generic freshness signals (mtime vs doc date, broken
  pointers) whether or not the Noizu lane ran.
