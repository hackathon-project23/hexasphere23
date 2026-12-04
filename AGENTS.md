# Hexasphere23 — Engineering Guide (AGENTS.md)

This file is the standing operating guide for every agent working in this repository.
Read it together with `docs/PROJECT_MEMORY.md` and `docs/STATUS.md` before starting work.

## 1. Project identity

| Item | Value |
| --- | --- |
| GitHub organization | `hackathon-project23` |
| Repository | https://github.com/hackathon-project23/hexasphere23 |
| Local path | `C:\Users\ELHAM\hexasphere23` |
| Product | **TBD — awaiting the official hackathon problem statement** |
| Backend hosting | Render (workspace: `My Workspace`) |
| Frontend hosting | Cloudflare (Workers/Pages) |
| Current phase | Phase 0 — discovery and requirements |

Do not invent the product, features, stack, or business model. Requirements come from the
official hackathon problem statement, supplied by the human team and recorded in
`docs/PROJECT_MEMORY.md`.

## 2. Sources of truth

1. Official hackathon problem statement and judging criteria.
2. `docs/PROJECT_MEMORY.md` — requirements, architecture, decisions, environment variable names.
3. `docs/STATUS.md` — current progress, blockers, next actions.
4. This file — engineering standards and rules.
5. The code and tests themselves.

If these conflict, stop and ask. Never silently pick one.

## 3. Engineering standards

- Choose the **simplest stack that satisfies the requirements**. No microservices, queues, or
  extra infrastructure without a recorded reason.
- Prefer free-tier services. Record any cost risk before enabling a paid capability.
- Keep modules small and named for their responsibility. Prefer clear code over clever code.
- All configuration comes from environment variables. Never hardcode secrets, URLs of private
  systems, or credentials.
- Inputs are validated at the boundary (HTTP handlers, forms, external callbacks).
- Errors are handled explicitly. No empty `catch` blocks. User-facing errors must not leak
  stack traces or internal details.
- Logs are structured and must not contain secrets, tokens, passwords, or personal data.
- Every non-trivial change includes or updates tests.
- Update documentation and project memory in the same change as the code.

## 4. Repository workflow

- `main` stays stable and deployable.
- `main` is protected: pull requests are required, `CI result` and `Secret scan (gitleaks)`
  must pass, and the branch must be up to date before merging. Auto-merge (squash) is
  enabled, so a green PR merges without manual steps.
- Work on feature branches: `feature/<area>`, `fix/<area>`, `chore/<area>`.
- Commit in small, meaningful units with imperative messages.
- Do not commit secrets, `.env` files, local databases, build output, caches, or virtual
  environments. Maintain `.gitignore` before adding a stack.
- Do not overwrite or revert teammates' work. Rebase/merge deliberately and resolve conflicts.
- Open a pull request for anything non-trivial. Describe what changed, why, how it was tested,
  and any deployment or cost impact.
- Never force-push a shared branch.

## 5. Security rules

- Secrets live only in the host's environment configuration or an ignored local file.
- Never print, commit, log, screenshot, or paste secret values into chat or documentation.
- Record environment variable **names** only, never values.
- Enforce authorization on the server for every protected action; never rely on the client.
- Apply least privilege to GitHub Apps, Render API keys, Cloudflare tokens, and OAuth grants.
- Validate and sanitize all external input; parameterize database queries.
- Review dependencies before adding them. Avoid unmaintained packages.

## 6. Testing rules

- Write unit tests for business logic, integration tests for APIs and data access, and
  end-to-end tests for critical user journeys.
- Run the relevant suite before reporting success. Never claim tests pass unless they ran.
- A change is not done until the build and tests pass locally (or CI confirms them).
- Record the exact commands and results in the handover.

## 7. Deployment rules

- Deployment targets: Render (backend/API) and Cloudflare (frontend/edge).
- Use free-tier plans unless a paid resource is explicitly approved.
- Do not create, deploy, or delete services during discovery.
- Deploy only from a reviewed branch/commit with passing tests.
- Verify the live deployment (health check, critical journey, logs) before claiming success.
- Keep rollback simple: know the previous deploy/commit before promoting a new one.

## 8. Approval gates

Request explicit human approval before:

- Creating billable resources or activating paid plans.
- Purchasing domains or changing billing.
- Deleting services, data, or branches with unmerged work.
- Destructive database migrations or production data changes.
- Changing organization-level permissions or security boundaries.
- Exposing a service publicly in a way that changes the security model.
- Using a paid API or paid model.
- Deploying a major production change whose consequences are not yet approved.

Account authorization, browser consent, and secret entry are always human actions.

## 9. Memory and skills

- Project memory: `docs/PROJECT_MEMORY.md`.
- Status: `docs/STATUS.md`.
- Pipeline design and runbook: `docs/AUTOMATION.md`.
- Project skills: `.opencode/skills/<skill-id>/SKILL.md`.
- Reuse global skills instead of duplicating them:
  - Render: `render-mcp`, `render-deploy`, `render-web-services`, `render-static-sites`,
    `render-postgres`, `render-env-vars`, `render-blueprints`, `render-debug`, `render-monitor`.
  - Cloudflare: install the official Cloudflare skills, then reuse them.
- Skills must reference these docs and stay consistent with them.

## 10. Definition of done

A task is complete only when:

1. The requirement is implemented and matches the agreed design.
2. Inputs, errors, and authorization are handled.
3. Tests were added/updated and actually run.
4. Documentation and project memory are updated.
5. The changed files and test results are reported.
6. Deployment status (if any) was verified live.
7. No secrets or credentials were exposed.
