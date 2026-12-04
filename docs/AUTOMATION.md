# Hexasphere23 — Automation Runbook

How the pipeline works, what runs when, and what a human must still approve.
This file is the operating manual for `.github/workflows/`.

## Pipeline at a glance

```
push to feature branch
        │
        ▼
   open PR ──► CI (ci.yml) ────────────┐
        │        · stack detection      │
        │        · format / lint        │
        │        · typecheck            │
        │        · tests                │
        │        · build                │
        │                              │
        └─► Security (security.yml) ───┤
                 · gitleaks            │
                 · tracked-.env guard  │
                 · dependency audit    │
                                       ▼
                              human approval to merge
                                       │
                                       ▼
                              merge to main
                                       │
                    ┌──────────────────┴──────────────────┐
                    ▼                                     ▼
        Render auto-deploy                   Cloudflare auto-build
        (Git integration, main)              (Git integration, main)
                    │                                     │
                    └──────────────────┬──────────────────┘
                                       ▼
                             Smoke (smoke.yml)
                             · backend /health
                             · frontend availability
                                       │
                                       ▼
                     Monitor (monitor.yml, every 30 min)
                     · endpoint health
                     · opens/closes a tracking issue
                                       │
                                       ▼
                    Status report (status-report.yml)
                    · updates the "Project Status" issue daily
```

## Workflows

| File | Trigger | Purpose |
| --- | --- | --- |
| `ci.yml` | every PR, push to `main`, manual | Detect stack, install, format/lint/typecheck/test/build |
| `security.yml` | every PR, push to `main`, weekly, manual | Secret scan, tracked-`.env` guard, dependency audit |
| `smoke.yml` | push to `main`, manual | Verify live backend health and frontend availability |
| `monitor.yml` | every 30 minutes, manual | Availability check; opens or closes a failure issue |
| `status-report.yml` | daily, PR events, push to `main`, manual | Rebuild the "Project Status" issue from real data |

### Why CI is stack-agnostic

The repository has no application code yet. Each job activates only when the matching
manifests exist:

- Node job → `package.json` (supports `npm`, `pnpm`, `yarn` lockfiles)
- Python job → `requirements.txt` or `pyproject.toml`
- Neither → CI passes with an explicit notice instead of a false green

Scripts are invoked with `--if-present`, so a missing `lint` or `test` script is skipped
rather than treated as success. When the stack is chosen, add the real scripts to
`package.json` and they run automatically with no workflow edit.

## Deployment model

**Deploys are platform-native, not Actions-driven.** This is deliberate: driving Render or
Cloudflare from GitHub Actions *and* leaving their Git integrations enabled causes every
merge to deploy twice.

- **Render** — connect the repository, branch `main`. Render builds and deploys on merge.
- **Cloudflare** — connect the repository (Workers Builds or Pages Git integration).
  Cloudflare builds in the cloud, which matters because local Wrangler is unreliable on
  this Windows 10 host and WSL has no distribution installed.

  The `cloudflare-workers-and-pages` GitHub App is installed with access to this repository,
  so the Git connection needs no extra token. The Cloudflare MCP server is connected but was
  authorised with read-only scopes (`user:read`, `account:read`): it can inspect, not create
  or deploy. Creating the project is therefore a one-time dashboard step (or requires a
  scoped API token); every deploy after that is automatic on merge.

GitHub Actions does not deploy. It gates the merge, then verifies the live result.

If you later prefer Actions-driven deploys, disable the platform Git integration in the same
change. Never both.

## Repository configuration (names only, never values)

Create these under **Settings → Secrets and variables → Actions**.

Variables (non-secret):

| Name | Used by | Meaning |
| --- | --- | --- |
| `BACKEND_HEALTH_URL` | smoke, monitor, status-report | Backend `/health` URL |
| `FRONTEND_URL` | smoke, monitor, status-report | Public frontend URL |
| `CLOUDFLARE_ACCOUNT_ID` | status-report | Cloudflare account for reporting |

Secrets (only if the optional reporting integrations are enabled):

| Name | Used by |
| --- | --- |
| `RENDER_API_KEY` | status-report (Render service list) |
| `CLOUDFLARE_API_TOKEN` | status-report (Pages projects) |

`GITHUB_TOKEN` is provided automatically. Workflows skip cleanly when a variable is unset,
so partial configuration never produces false failures.

## Failure recovery loop

When a check fails:

1. Identify the failing job and step from the run.
2. Collect logs (Actions log, Render deploy log, Cloudflare build log).
3. Determine the root cause. Do not guess.
4. Prepare a safe fix on a branch.
5. Run the relevant checks locally or via a draft PR.
6. Open a corrective PR. A human merges.
7. Verify recovery: smoke passes, monitor closes the issue.

**Retry cap: two automated attempts.** If the second fix fails, stop and escalate with the
evidence collected. Endless retry loops are prohibited.

## Approval gates

No automation here bypasses these. A human must approve:

- Creating Render services or Cloudflare projects.
- Entering secret values.
- Merging to `main` (until enforced branch protection exists).
- Paid resources, billing, domains.
- Destructive database operations or data deletion.
- Organization-level permission changes.
- Public exposure of an internal service.

## Branch protection

`main` is protected (enabled once the repository became public):

- Pull request required; direct pushes are rejected.
- Required checks: `CI result` and `Secret scan (gitleaks)`.
- Branch must be up to date with `main` before merging.
- Force pushes and branch deletion are blocked.
- Conversation resolution is required.
- Admin enforcement is **off**, so an administrator can override in a genuine emergency.
  Overriding is an incident, not a shortcut: record why in the PR.

Auto-merge (squash) is enabled at repository level, so a PR that passes its checks merges
itself. `delete_branch_on_merge` is enabled, so merged branches are cleaned up automatically.

To change the required checks, edit the protection rule — do not disable it to land a
failing change.

## Adding the stack

When the problem statement arrives:

1. Record the stack decision in `docs/PROJECT_MEMORY.md`.
2. Add the app with real `lint`, `typecheck`, `test`, `format:check`, and `build` scripts.
3. Add stack-specific VS Code extensions to `.vscode/extensions.json`.
4. Add `render.yaml` (after approval) or connect Render via the dashboard.
5. Connect Cloudflare after the GitHub App has repository access.
6. Set `BACKEND_HEALTH_URL` and `FRONTEND_URL` once services exist.
7. Run one dry PR end to end and confirm every gate fires.
