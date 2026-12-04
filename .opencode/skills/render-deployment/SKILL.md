---
name: Render Deployment
description: Deploy and operate Hexasphere23 on Render. Use for service configuration, environment variables, health checks, deploys, logs, rollback, and free-tier verification.
---

# Render Deployment

Reuse the global Render skills instead of duplicating them:
`render-mcp`, `render-deploy`, `render-web-services`, `render-private-services`,
`render-postgres`, `render-env-vars`, `render-blueprints`, `render-debug`, `render-monitor`,
`render-static-sites`, `render-scaling`.

Render MCP is authenticated. Workspace: `My Workspace` (`tea-dc8rsdjm8hqs73cano1g`). Always pass
the workspace ID explicitly. Verify auth with `list_workspaces` before operations.

## Pre-deploy

1. Confirm the target branch/commit and that tests pass.
2. Confirm free-tier compatibility (instance type, databases, bandwidth).
3. List required environment variable **names**; values are entered by a human.
4. Confirm build/start commands and the health endpoint.
5. Review the deployment plan with the user for any billable or production-impacting change.

## Deploy

- Prefer Git-connected deploys or a reviewed `render.yaml` Blueprint.
- Do not create services, databases, or paid resources without approval.
- Deploy only from a reviewed commit.

## Post-deploy verification

- [ ] Deploy status is live/healthy, not merely triggered.
- [ ] Health endpoint returns success.
- [ ] Critical user journey works on the deployed URL.
- [ ] Logs show no errors or secret leakage.
- [ ] Environment variables are present (names only in reports).
- [ ] Rollback target (previous deploy/commit) is known.

## Reporting

Report service name, branch/commit, deploy ID or status, verification results, and any cost or
security concern. Never report success without a live check.
