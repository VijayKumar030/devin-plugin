# AI-DLC Plugin Rules

- Treat the existing AI-DLC repository as the source of truth for its
  methodology, stages, agents, and harness behavior.
- Read the source repository's `AGENTS.md` and relevant `core/`, `harness/`,
  and `docs/` files before acting.
- Never modify AI-DLC source files while working through this plugin.
- Keep orchestration in `skills/aidlc/SKILL.md`; do not create separate
  skills for individual agents.
- Keep `workflows/01-*.md` through `workflows/33-*.md` as pointers to canonical
  stage definitions. Do not copy or paraphrase stage methodology into them.
- Follow the routing rules: `/aidlc` runs the full workflow; an explicit agent
  request runs only that agent; otherwise infer intent and choose one agent.
