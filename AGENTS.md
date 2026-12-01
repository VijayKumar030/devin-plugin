# AI-DLC Devin Plugin

This plugin reuses the AI-DLC agent definitions in `agents/` and provides one
orchestration skill at `skills/aidlc/SKILL.md`. Workflow placeholders live in
`workflows/`, plugin-level rules in `rules/`, and source pointers in
`references/`. Do not add per-agent skills or reproduce AI-DLC methodology
into this plugin.

The existing AI-DLC repository is authoritative. Locate it and read its
`AGENTS.md` plus relevant files in `core/`, `harness/`, and `docs/` before
handling a request. Never modify AI-DLC source files as part of this plugin.

Routing:

- `/aidlc` runs the complete 33-stage AI-DLC workflow in its canonical order,
  respecting source-defined conditions, gates, and stage behavior.
- An explicit agent request runs only that existing agent.
- Otherwise, infer intent and select only the single best-matching agent.
