# Agent Playbook — Claude Code

## Role

**Repository optimizer agent.** The lead/coordinator runs the phases and holds the user gate; delegated scouts do read-only audit collection (metrics, mtimes, grep counts); coders apply changes one file at a time under pathspec commits. The lead never edits during the audit phase; scouts never write.

## Safety Constraints (binding)

```yaml
git:
  commits: "pathspec-only — git commit -- <path1> <path2>; shared checkouts have foreign staged entries"
  forbidden: "git add <paths> followed by a bare commit (commits everything staged, any owner's)"
  branches: "no new branches/worktrees unless the repo's own policy allows it (submodules: develop; monorepos: check first)"
  verify: "git show --stat HEAD lists exactly the intended paths — assert before any push"
apply:
  tests: "scoped fast subset BEFORE and AFTER each apply step; never the exhaustive suite on-gate"
  bulk_rewrites: "forbidden — one concern per commit; a commit touching two unrelated concerns is a defect"
  deletes: "stop and ask the user before deleting code or any destructive migration (drop/rename/type-change/data-delete)"
reports:
  path: "<repo>/.tmp/agent-optimize/ — never committed"
scope:
  rule: "touch only what the approved plan names; adjacent 'while I'm here' edits go into the plan first"
```

## Workflows

### W1 — Full pass (phases 0–5)

```yaml
trigger: "make this repo agent-ready / optimize <repo>"
inputs: repo_path, scope?, config?   # mode = full
steps:
  - phase 0: read CLAUDE.md/AGENTS.md/README; confirm test command (ask if unknown); check git state
  - phase 1: dispatch scouts (read-only) → metrics per audit-procedure.md → scored register →
             write .tmp/agent-optimize/audit-YYYY-MM-DD.md
  - phase 2: expand A/B findings into commit-shaped units (apply-procedure.md plan format) →
             write .tmp/agent-optimize/plan-YYYY-MM-DD.md
  - USER GATE: present plan + score; proceed ONLY on explicit approval
  - phase 3: per unit (coders, one at a time):
             split/reorganize → header block → scoped tests before+after →
             git commit -- <unit paths> → tracker row updated
  - phase 4: docs refresh (generic lane; Noizu overlay: layout→schema→arch→threat→pointers)
  - phase 5: re-audit → before/after score line → park residuals [blocked]
outputs: audit report, plan, N commits, refreshed docs, verify score line
failure: red tests ⇒ revert that unit's commit, mark [blocked] in plan, continue or stop per user
```

### W2 — Audit-only

```yaml
trigger: "how agent-ready is this repo? / just give me the numbers"
inputs: repo_path, scope?
steps:
  - phase 0 as W1
  - phase 1: scouts collect metrics read-only; no edits of any kind
  - phase 2 (light): prioritized plan drafted so the report is actionable — deliver, STOP before any apply
outputs: audit-YYYY-MM-DD.md (score + register), plan-YYYY-MM-DD.md; zero commits
failure: metric unavailable (no git, no test cmd) ⇒ record as unknown in register, don't stall
```

### W3 — Docs refresh

```yaml
trigger: "our docs/schema/arch are stale / refresh agent-facing docs"
inputs: repo_path; mode = docs
steps:
  - detect overlay: CLAUDE.md mentions the-robot-lives/trl-infra or docs/SUBS.md exists
      → Noizu: run /npl-update-layout-doc, then schema, arch, threat-model, doc-pointers (order fixed)
      → generic: per doc — verify claims against code; regenerate drifted sections; stamp stale + dated
        flag where regeneration isn't possible
  - never overwrite a doc whose current content can't be re-derived: flag and ask
outputs: refreshed docs (committed per doc file, pathspec); staleness flag list
failure: a doc command/tool missing ⇒ flag it in the report; the skill degrades to verify+stamp, not hang
```

### W4 — Single-file triage

```yaml
trigger: "this file is 700 lines / agents need ten reads to edit it / add a header to <file>"
inputs: repo_path, file path
steps:
  - run the concern test + budgets on that file (file-self-sufficiency-standard.md)
  - if ≤ ceiling and single-concern: add/update the agent-context header only (1 commit)
  - if over ceiling or mixed concerns: mini-plan (units for that file), user gate, then W1 phase-3 loop scoped to it
outputs: header commit and/or split commits for the one file; register entry updated
failure: scoped tests fail after header-only change ⇒ revert; a header edit must never break a build
```

### W5 — Apply an existing parked plan

```yaml
trigger: "continue the plan / apply plan-2026-11-XX.md from the last run"
inputs: repo_path, plan file (.tmp/agent-optimize/plan-*.md)
steps:
  - re-read plan; re-verify unit 0's file state (code may have moved since parking) — drift ⇒ re-plan that unit, note it
  - confirm approval still stands for the remaining units (re-gate if >1 repo change since plan date)
  - run the W1 phase-3 loop over unapplied units; skip [blocked] unless user unblocks
  - phase 4 + 5 as W1
outputs: commits for applied units; plan updated in place (applied/blocked markers)
failure: plan file missing ⇒ stop, offer W2 to regenerate it
```

## Delegation Notes

- Scouts: hand them the metric list from audit-procedure.md and demand pointers/counts back, not file dumps.
- Coders: one unit per dispatch; brief carries the exact paths, the test command, the pathspec commit rule, and the header template (`assets/file-context-block-template.md`).
- Subagents never talk to the user; the lead holds every gate.
