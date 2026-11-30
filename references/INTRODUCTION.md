---
skill: agent-optimize
version: "1.0"
compatible_with: [claude-code]
last_updated: 2026-11-11
---

# INTRODUCTION — agent-optimize

## Summary

This skill audits a git repository for AI-agent workability and optimizes it: splits oversized mixed-concern files, reorganizes code so each file is a self-sufficient edit target, adds inline `agent-context` header blocks declaring what each file works with, and refreshes or flags the project's agent-facing docs. It runs plan → gated apply — audit, prioritized commit-shaped plan, explicit user approval, then one file per commit with test gates. The portable core requires only a git repo and a known test command; a Noizu overlay lane adds `/npl-update-*` doc-refresh handoffs and is strictly advisory. All bulk artifacts (reports, plans) are written under `<repo>/.tmp/agent-optimize/` and never committed.

## Input Contract

```yaml
inputs:
  arguments:
    repo_path:
      type: string
      required: true
      description: git repo root to optimize
      example: "~/Work/Space/Noizu/Projects/semtext.dev"
    mode:
      type: enum
      values: [audit, plan, apply, docs, full]
      default: full
      example: "audit"
    scope:
      type: glob/list
      required: false
      description: limit audit+apply to these paths
      example: "lib/orders/**, test/orders/**"
    config:
      type: path
      required: false
      description: repo-local overrides (budgets, test command, doc targets)
      example: ".agent-optimize.yaml"
```

## Output Contract

```yaml
outputs:
  artifacts:
    - path: "<repo>/.tmp/agent-optimize/audit-YYYY-MM-DD.md"
      description: scored findings register (A/B/C tiers, per-metric evidence)
    - path: "<repo>/.tmp/agent-optimize/plan-YYYY-MM-DD.md"
      description: prioritized commit-shaped plan, one unit per file
    - path: "git log"
      description: applied commits — exactly one file concern each, pathspec-committed
    - path: "<source files>"
      description: inline agent-context header blocks added/updated during apply
    - path: "docs/"
      description: refreshed docs + pointer registry (layout, schema, arch, threat, pointers)
  side_effects:
    - file splits (new files + shims) — commit-gated
    - header additions in source files — commit-gated
    - doc regeneration — commit-gated, never silently overwrites
  handoff:                     # advisory only; this skill never hard-depends on it
    to: [refactoring-engineer, threat-modeler, technical-writer]
    when:
      refactoring-engineer: deep single-function rework found during audit
      threat-modeler: STRIDE modeling depth beyond the docs sweep
      technical-writer: doc prose quality, not just freshness
```

## Conventions

```yaml
conventions:
  naming:
    reports: "audit-YYYY-MM-DD.md / plan-YYYY-MM-DD.md in <repo>/.tmp/agent-optimize/"
    new_files: "named for the single concern they own (Orders.Policy → policy.ex)"
    header_field: "refreshed: <date> + audit id"
  structure:
    reads: "CLAUDE.md / AGENTS.md / README.md if present — the repo's own rules win"
    budgets: "existing repo budgets honored; § Budgets defaults only when undeclared"
    writes: "reports to <repo>/.tmp/agent-optimize/ (NEVER committed)"
    docs_targets: "docs/ per the layout the repo already uses"
  anti_patterns:
    - never bulk-rewrite a file during apply — one concern, one commit
    - never hand-summarize neighbor internals in headers — declare the relationship, point, stop
    - never commit .tmp/agent-optimize/ reports
    - never split unrelated concerns in one commit
  prerequisites:
    - git state clean enough to work in (verify before first commit; ask if unclear)
    - known test command — ask the user if the repo does not declare one
    - no violation of the repo's branch policy (monorepos: check before writing)
```

## Reading Order

| # | File | Why |
|---|---|---|
| 1 | `INTRODUCTION.md` | this contract — inputs/outputs/conventions |
| 2 | `SKILL.md` | philosophy, phases, budgets, guides |
| 3 | `agent-playbook.claude-code.md` | role, safety constraints, W1–W5 workflows |

Deep references are task-routed; see the Reference Guide table in `SKILL.md`.

## Quick Examples

**1. Score a repo, change nothing** — `mode: audit` on `repo_path: ~/work/api-server`. Phases 0–2: read CLAUDE.md/README, compute metrics (`wc -l` p90, concern-mix grep, header coverage, doc mtimes), write `audit-2026-11-11.md` with a /10 score and A/B/C register, stop.

**2. Split one god-file with approval** — `mode: apply`, `scope: "lib/billing.ex"`. Audit the scope, write a commit-shaped plan (e.g. `Billing.Schema` / `Billing.Policy` / `Billing.Client` + shims), present it, wait for the user's OK, then per unit: split → `agent-context` header → scoped tests → `git commit -- <paths>`.

**3. Docs only, Noizu repo** — `mode: docs`. Detect the overlay (CLAUDE.md mentions `the-robot-lives`), run `/npl-update-layout-doc` → schema → arch → threat-model → doc-pointers in order; flag anything the commands cannot fix.
