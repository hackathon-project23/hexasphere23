# Hexasphere23 — Project Engineering Memory

> Single source of truth for requirements, architecture, and decisions.
> Update this file at every meaningful milestone. Never store secrets here.

- Last updated: 2026-12-04
- Current phase: Phase 0 — discovery and requirements
- Status owner: OpenCode (implementation), ChatGPT (technical review), human team (approval)

## 1. Problem statement

**NOT PROVIDED YET.** Awaiting the official hackathon problem statement and judging criteria.
Do not infer or invent the product.

## 2. Users and value proposition

- Target users: TBD
- Problem being solved: TBD
- Value proposition: TBD
- Success metric for judges: TBD

## 3. Functional requirements

TBD — to be derived from the problem statement.

## 4. Non-functional requirements

TBD. Default expectations once requirements arrive:

- Responsive on desktop, tablet, and mobile.
- Accessible (keyboard, labels, contrast, focus states).
- Secure by default; server-side authorization.
- Free-tier compatible.
- Observable (health check, logs, structured errors).
- Repeatable deployment through GitHub → Render/Cloudflare.

## 5. Technology stack

**TBD.** Selection criteria, in order:

1. Fits the problem statement and judging criteria.
2. Simplest reliable option.
3. Free-tier friendly.
4. Easy to deploy from this repository.
5. Maintainable by the team.

## 6. Database schema and relationships

TBD. Record tables, columns, keys, constraints, indexes, and relationships here once chosen.
Migrations must be reversible unless a destructive change is explicitly approved.

## 7. API contracts

TBD. For each endpoint record: method, path, auth requirement, request schema, response schema,
error codes, and validation rules.

## 8. Frontend architecture

TBD. Record routing, state management, component structure, design system, and API client.

## 9. Backend architecture

TBD. Record framework, module layout, validation, auth, error handling, and external services.

## 10. AI architecture

Conditional — implement only if the problem statement requires it. If used, record:

- Provider/model and why.
- Prompt and context strategy.
- Validation, retries, timeouts, fallback behavior.
- Cost controls and usage tracking.
- Data privacy boundaries (what is sent externally).

## 11. Deployment architecture

| Layer | Platform | Status |
| --- | --- | --- |
| Source control | GitHub `hackathon-project23/hexasphere23` | Public repo; `main` protected, auto-merge on |
| Backend/API | Render, workspace `My Workspace` | MCP authenticated, no services yet |
| Frontend/edge | Cloudflare | GitHub App has repo access; MCP connected (read scopes); no projects yet |

Pipeline: feature branch → PR → tests/build → merge → platform auto-deploy → live verification.

CI/CD is defined in `.github/workflows/` and documented in `docs/AUTOMATION.md`:
`ci.yml` (stack-detecting build/test), `security.yml` (secret scan, env guard, audit),
`smoke.yml` (post-merge live checks), `monitor.yml` (30-minute availability checks),
`status-report.yml` (daily status issue from real platform data).
Deploys are platform-native; Actions never deploy, so no duplicate builds occur.

## 12. Environment variable names

**None defined yet.** Record names only, never values. Expected categories:

- Runtime: `NODE_ENV`, `PORT`
- Database: `DATABASE_URL`
- Auth: session/JWT secret names
- External APIs: provider key names

## 13. Current progress

- Repository created with `README.md` only.
- Git remote verified; branch `main` clean and in sync.
- GitHub CLI authenticated as `usmancodex1` with `repo`/`workflow` scopes; admin on the repo.
- Render MCP authenticated; workspace `My Workspace` (`tea-dc8rsdjm8hqs73cano1g`) reachable.
- Cloudflare MCP not configured yet.
- Cloudflare GitHub App is installed on the organization, but repository access to
  `hexasphere23` is not yet verified.

## 14. Known bugs and technical debt

None yet — no application code exists.

## 15. Decisions log

| ID | Decision | Rationale | Status |
| --- | --- | --- | --- |
| D-001 | Backend on Render, frontend on Cloudflare | Approved infrastructure direction | Accepted |
| D-002 | Use free tiers unless approved | Hackathon budget constraint | Accepted |
| D-003 | Do not invent product requirements | Requirements must come from the official statement | Accepted |
| D-004 | Project memory + project skills in repository | Durable engineering context for the team | Accepted |
| D-005 | Commit shared `.vscode/settings.json` + `extensions.json` only | Consistent formatting/lint locally without tracking user state | Accepted |
| D-006 | Repo-local git identity uses GitHub noreply address | Avoids leaking personal email in commit history | Accepted |
| D-007 | Platform-native deploys, Actions gates and verifies | Actions-driven deploys plus native Git integration would deploy twice | Accepted |
| D-008 | Stack-agnostic CI that activates on manifest detection | No stack chosen yet; avoids false green and workflow rewrites | Accepted |
| D-009 | Monitoring opens a single tracking issue, retry cap of 2 | Prevents issue spam and endless retry loops | Accepted |
| D-010 | Repository changed from private to public | Private free repos cannot enforce rulesets or branch protection | Accepted |
| D-011 | Protect `main`: PR required, required checks, no force push | Keeps `main` stable and makes auto-merge safe | Accepted |
| D-012 | Auto-merge enabled; squash merges | Turns green checks into an automatic merge without human glue | Accepted |
| D-013 | Cloudflare deploys via Git integration, not the MCP token | MCP OAuth is read-only and cannot create or deploy; the GitHub App already has repo access | Accepted |

## 16. Pending decisions

- Product scope and MVP features (blocked on problem statement).
- Technology stack and database.
- Authentication model.
- Whether AI features are required.
- Cloudflare Workers vs Pages for the frontend.
- CI provider and test commands.

## 17. Risks and dependencies

- Problem statement not yet available — blocks all product work.
- Cloudflare repository access unverified — blocks Git-connected Cloudflare deploys.
- Windows 10 host: Wrangler is officially unsupported locally; prefer Cloudflare-side builds
  or WSL2.
- No `.gitignore` or stack yet; add both before the first application commit.
