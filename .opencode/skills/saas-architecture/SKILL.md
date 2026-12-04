---
name: SaaS Architecture
description: Design and document the Hexasphere23 system architecture. Use when choosing a stack, defining components, data flow, authentication, deployment topology, or recording architecture decisions.
---

# SaaS Architecture

Read `AGENTS.md`, `docs/PROJECT_MEMORY.md`, and the official problem statement before starting.
Never invent requirements.

## Workflow

1. Restate the problem, target users, and judging criteria in your own words.
2. List constraints: time, team size, free-tier limits, hosting platforms, required integrations.
3. Define the smallest MVP that demonstrates the core value.
4. Propose at most two viable architectures. For each: components, data flow, auth, deployment,
   cost, and failure modes.
5. Choose the simplest option that satisfies the requirements and record why.
6. Produce:
   - Component and data-flow diagram (Mermaid).
   - Data model outline and relationships.
   - API surface outline.
   - Authentication/authorization model.
   - Deployment topology (GitHub → Render/Cloudflare).
   - Environment variable **names**.
   - Risks and open questions.
7. Write an ADR entry in `docs/PROJECT_MEMORY.md` (decisions log) and update `docs/STATUS.md`.

## Guardrails

- No microservices, queues, or extra infrastructure without a recorded need.
- No paid services or paid models without approval.
- No product features that the problem statement does not support.
- Prefer managed free-tier services over self-hosted infrastructure.

## Validation checklist

- [ ] Every requirement maps to a component or explicitly deferred.
- [ ] Auth and authorization are server-enforced.
- [ ] Data flow shows where sensitive data travels.
- [ ] Free-tier limits were checked for each service.
- [ ] Failure and rollback paths are described.
- [ ] Docs and memory updated.
