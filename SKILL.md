---
name: agent-optimize
description: >
  Audit and optimize a codebase for AI-agent development: split oversized
  mixed-concern files, organize code so each file is a self-sufficient edit
  target, add inline per-file context headers declaring what each file works
  with, and keep project docs (layout, schema, architecture, threat model, doc
  pointers) fresh. Use this skill when the user wants to make a repo
  agent-ready, stop agents reading half the codebase to make one change, break
  up god-files, add "works-with" context to files, or refresh drifted project
  docs — even if they don't say "agent readiness". Also trigger when users
  mention context explosion, file-size budgets, modularity for coding agents,
  CLAUDE.md or docs upkeep, or codebase onboarding for LLM agents.
---

# Agent Optimize

Make any codebase agent-ready: self-sufficient files, inline context, fresh docs.

## Overview

This skill audits a repository for AI-agent workability and then fixes what the audit finds: oversized mixed-concern files get split into one-concern files, each file gains an inline `agent-context` header declaring what it works with (pointers, not prose), and the project's agent-facing docs (layout, schema, architecture, threat model, doc pointers) are refreshed or explicitly flagged as stale. Everything runs plan → gated apply: nothing is rewritten without an approved plan, and every change lands as its own reversible, per-file commit with test gates around it.

The portable core works on any git repo with zero vendor tooling. Repos in the Noizu portfolio get an overlay lane (`references/noizu-overlay.md`) that hands the docs-refresh phase to the `/npl-update-*` commands — advisory, never a hard dependency.

Capabilities:

- **Agent-readiness audit** — M1–M7 cheap metrics scored across six weighted dimensions (size & concern-mix, context headers, pointers, docs freshness, tests, structure) into a /10 score and an A/B/C findings register
- **Prioritized split/reorganize plan** — commit-shaped units ordered by churn × size
- **Gated per-file apply** — one file per commit, scoped tests before + after, pathspec commits only
- **Inline `agent-context` headers** — ≤15-line per-file headers: purpose, owns, works-with, invariants, refreshed
- **Docs-freshness sweep** — generic regeneration lane + Noizu `/npl-update-*` overlay lane
- **Re-audit verification** — before/after score, residual findings parked in the plan

## Core Philosophy

1. **One file, one read, one edit.** The unit of agent work is a file. A file that requires reading five neighbors before it can be safely edited is a defect — fix the file, not the agent.
2. **Pointers over prose.** Never hand-summarize another file inside a comment. Declare the relationship and point at the neighbor (path + symbol, doc-pointer token, doc digest); pointers survive refactors, hand summaries rot.
3. **Fresh docs or flagged docs.** Staleness must be visible — dates, checksums, refresh commands — never silently wrong. An agent trusts docs; a stale doc silently poisons every edit downstream.
4. **Plan before scissors.** Audit → prioritized plan → user gate → gated apply. Every split is its own reversible commit; bulk rewrites are forbidden, not just discouraged.
5. **The next agent is the user.** Optimize for the reader's context budget, not human aesthetics. Every header line and doc bullet must earn its place against a token count.

## When to Use This Skill

- **Repo onboarding for agents** — "make this repo workable for Claude/codex"; a coding agent will be pointed at a codebase it has never seen.
- **Context explosion** — "agents keep running out of context / reading too many files to make one change"; edits require ten file reads because nothing declares its relationships.
- **God-file breakup** — 500+ line files mixing schema, policy, I/O client, broadcasting, presentation; every edit touches a megaphone.
- **Per-file context headers** — adding `agent-context` blocks (purpose / owns / works-with / invariants) so an agent can edit one file correctly in isolation.
- **Docs drift** — layout, schema, architecture, threat-model, or doc-pointer docs behind the code; agents act on stale maps.
- **Pre-handoff readiness check** — auditing a repo before letting agents loose on it, with a scored report and a plan.

> For deep single-function refactoring, see **refactoring-engineer** (`~/.claude/skills/refactoring-engineer/SKILL.md`).

> For full STRIDE modeling of a new service, see **threat-modeler** (`~/.claude/skills/threat-modeler/SKILL.md`).

> For prose quality in regenerated docs, see **technical-writer** (`~/.claude/skills/technical-writer/SKILL.md`).

> For the verify-the-thing pass after apply, see **sdet-engineer** (`~/.claude/skills/sdet-engineer/SKILL.md`).

## Core Content

### Budgets (defaults; repo-overridable via `config`)

| Artifact | Target | Hard ceiling | Over ceiling ⇒ |
|---|---|---|---|
| Source file | ≤300 lines | >500 triggers inspection | concern test decides; split only if mixed-concern |
| Context header | ≤15 lines | 20 | trim to relationships, move detail to owning doc |
| Module README | ≤100 lines | 150 | extract to docs/ |
| Docs (per file) | repo's own budget | — | flag in audit |
| Function | single screen | ~60 lines | extract helper (advisory, not dogma) |

Line counts are inspection triggers, not the gate — the self-sufficiency checklist is the hard gate. A clean single-concern file over 500 lines passes inspection and stays: the defect this skill prices is read-amplification per edit, not size itself. Enforcement detail and the concern test: `references/file-self-sufficiency-standard.md`.

### Phases

| Phase | Name | One-liner | Owning reference |
|---|---|---|---|
| 0 | Triage | Resolve repo, mode, scope, test command; check git state is clean enough to work in | `references/agent-playbook.claude-code.md` |
| 1 | Audit | Scored read-only metrics pass → A/B/C findings register | `references/audit-procedure.md` |
| 2 | Plan | Expand findings into commit-shaped units, ordered churn × size | `references/apply-procedure.md` |
| 3 | Apply | Per-unit loop: split → header → scoped tests → pathspec commit | `references/apply-procedure.md` |
| 4 | Docs | Refresh or flag agent-facing docs (generic lane, Noizu overlay lane) | `references/noizu-overlay.md` |
| 5 | Verify | Re-audit; before/after score; park residual findings `[blocked]` | `references/audit-procedure.md` |

### Modes

| Mode | Phases | Deliverable |
|---|---|---|
| `audit` | 0–1 | Scored report only; no plan, no edits |
| `plan` | 0–2 | Report + prioritized plan; stop before applying |
| `apply` | 0–3 (or 3 against an existing plan) | Committed per-file changes |
| `docs` | 0, 4 | Refreshed / flagged docs only |
| `full` | 0–5 | End-to-end: audit → plan → gate → apply → docs → verify |

## Quick Start Guides

### A. Full pass on a new repo

1. Phase 0: confirm `repo_path`, mode `full`, scope, and the repo's test command (ask the user if unknown).
2. Phase 1: run the audit procedure; write the scored register to `<repo>/.tmp/agent-optimize/audit-YYYY-MM-DD.md`.
3. Phase 2: build `plan-YYYY-MM-DD.md` — commit-shaped units, highest churn × size first. **Present the plan and get explicit approval; never apply without it.**
4. Phase 3: per unit — split/reorganize, add the `agent-context` header, run the scoped fast test subset, pathspec commit one file at a time. Red tests ⇒ revert that unit, park `[blocked]`.
5. Phase 4: refresh agent-facing docs (generic lane, or `/npl-update-*` order in Noizu repos).
6. Phase 5: re-audit; report before/after score; hand residuals as the parked plan.

### B. Audit-and-plan report (mode `plan`)

1. Phases 0–2. Stop at the plan. Deliver the scored register and the prioritized plan; the user decides what happens next. Use when the repo owner wants the numbers before committing to surgery. (A scored report with no plan at all is mode `audit` — phases 0–1, per the Modes table.)

### C. Docs-refresh only

1. Phase 4 with mode `docs`: verify each doc against the code it describes; regenerate what drifted, and where regeneration is impossible, stamp the doc stale with a dated flag. Noizu repos: run the five `/npl-update-*` commands in order (layout → schema → arch → threat-model → doc-pointers).

## Reference Guide

### When to Read Each Reference

| Task | Read |
|---|---|
| Role definition, safety constraints, W1–W5 workflows | `references/agent-playbook.claude-code.md` |
| File budgets, concern test, split strategy, self-sufficiency gate | `references/file-self-sufficiency-standard.md` |
| Writing `agent-context` header blocks (fields, pointer forms, examples) | `references/inline-context-guide.md` |
| Running phase 1 (metrics, scoring, register tiers) | `references/audit-procedure.md` |
| Running phases 2–3 (plan format, user gate, per-unit loop) | `references/apply-procedure.md` |
| Working in a Noizu portfolio repo (overlay, `/npl-update-*`) | `references/noizu-overlay.md` |
| End-to-end example of a god-file split | `references/worked-example-monolith-split.md` |
| Emitting the audit report | `assets/audit-report-template.md` |
| Adding a header block to a source file | `assets/file-context-block-template.md` |

## Related Skills

- **refactoring-engineer** — deep single-function rework; this skill hands off there when the fix is inside one function, not across files.
- **threat-modeler** — STRIDE modeling depth beyond the docs sweep; we refresh an existing threat model, it builds one.
- **technical-writer** — prose quality for regenerated docs; used when doc content (not just freshness) needs work.
- **sdet-engineer** — verify-the-thing pass; confirm test gates actually ran, don't trust a green-looking loop.
- **code-auditor** — bug hunting is OUT of scope here; we audit *workability*, not correctness. Boundary: if the question is "is this code wrong", go there.
- In Noizu repos, the doc-refresh lane is the `/npl-update-*` commands (see `references/noizu-overlay.md`).

## Bundled Resources

**references/**
- `INTRODUCTION.md` — machine-readable input/output/conventions contract; read first.
- `agent-playbook.claude-code.md` — repository-optimizer role, safety constraints, W1–W5 workflows.
- `file-self-sufficiency-standard.md` — budgets, concern test, split strategy, organization rules, self-sufficiency gate.
- `inline-context-guide.md` — the `agent-context` header standard: fields, pointer forms, language examples, staleness contract.
- `audit-procedure.md` — phase 1: metrics, how to compute them cheaply, scoring, register tiers.
- `apply-procedure.md` — phases 2–3: plan format, user gate, per-unit apply loop, failure handling.
- `noizu-overlay.md` — Noizu-only lane: `/npl-update-*` commands, doc-pointer tokens, binding safety rules.
- `worked-example-monolith-split.md` — end-to-end fictional 640-line Phoenix context split, phases 0–5.

**assets/**
- `project-tracker.md` — phase tracker, per-unit apply checklist, park list, re-audit score line.
- `audit-report-template.md` — fillable scored audit report shape.
- `file-context-block-template.md` — `agent-context` header template in three language flavors + fill guide.

**scripts/**
- `audit-metrics` — M1–M7 metric collector (`--format json|md`, budget overrides, exit codes); implements the pinned commands (churn `rev-list --count --since=90.days HEAD --`, p90 0-based index) so phase 1 is one tool instead of eight hand-typed commands.
- `score-compute` — pinned AGENT-READINESS SCORE arithmetic; always prints the dimension table (an unscored-formula number is forbidden).

**hooks/**
- `post-tool-use.json` + `post-tool-use-context-reminder` — optional advisory PostToolUse hook: context-hygiene nudge after Edit/Write bursts; no-op safe (exits 0 on anything unexpected).

**agents/**
- `agent-optimize-auditor.md` — read-only phase-1 auditor subagent role (collect metrics + evidence, never edit, never score).
