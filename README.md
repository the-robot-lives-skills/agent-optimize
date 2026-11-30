# agent-optimize

Make any codebase agent-ready: self-sufficient files, inline context, fresh docs.

Audits a repo for AI-agent workability, splits oversized mixed-concern files,
adds inline per-file context headers, and keeps agent-facing docs fresh.
Plan → gated apply; one file per commit; tests before and after every change.

## Install

Via `llm-toolkit skill` using this repo's `catalog.yaml`, or symlink into
`~/.claude/skills/agent-optimize`.

## Usage

Invoke through the skill loader (Claude Code / Codex / Grok) with a repo path:

```
audit ~/work/myrepo
full pass on ~/work/myrepo, scoped to lib/orders
```

## Read

Start with `SKILL.md`. `references/` carries the standards, procedures, the
Noizu overlay, and a worked example. `assets/` holds the templates.
