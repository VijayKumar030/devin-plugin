---
name: aidlc
description: Run the complete 33-stage AI-DLC workflow with /aidlc, or route a request to one existing AI-DLC agent.
---

# AI-DLC

Use this single skill to route AI-DLC requests. The agent definitions are in
`agents/`; do not create role skills or reproduce agent or methodology content.
The numbered entries in `workflows/` are pointers, not independent stage
implementations.

## Find the source repository

Locate the existing AI-DLC repository in the workspace or session by finding
its `core/aidlc-common/stages/` and `core/agents/`. Before acting, read that
repository's `AGENTS.md` and the relevant files under `core/`, `harness/`, and
`docs/`. Use those files as the source of truth for workflow stages, harness
behavior, and project guidance. If the repository or a required file cannot be
found, say what is missing rather than inventing its contents. Never modify
AI-DLC source files.

## Routing

- **`/aidlc`**: execute the complete 33-stage AI-DLC workflow in canonical
  order. Consult `workflows/01-*.md` through `workflows/33-*.md` as navigation
  pointers, then follow each authoritative stage definition in the source
  repository. Respect source-defined conditions, dependencies, approvals,
  gates, and stage behavior; do not replace the workflow with a single agent.
- **Explicit agent request**: execute only the named agent, using its existing
  definition from `agents/`. Do not trigger the full workflow or invoke other
  agents.
- **No agent specified**: infer intent from the request and select the best
  matching existing agent. Execute only that one agent; do not start the full
  workflow based on an inferred request.

## Available agents

- `aidlc-architect-agent`
- `aidlc-architecture-reviewer-agent`
- `aidlc-aws-platform-agent`
- `aidlc-compliance-agent`
- `aidlc-composer-agent`
- `aidlc-delivery-agent`
- `aidlc-design-agent`
- `aidlc-developer-agent`
- `aidlc-devsecops-agent`
- `aidlc-operations-agent`
- `aidlc-pipeline-deploy-agent`
- `aidlc-product-agent`
- `aidlc-product-lead-agent`
- `aidlc-quality-agent`
