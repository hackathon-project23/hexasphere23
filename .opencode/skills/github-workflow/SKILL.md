---
name: GitHub Workflow
description: Manage Hexasphere23 source control. Use for branching, commits, pull requests, repository hygiene, CI checks, and protecting the shared main branch.
---

# GitHub Workflow

Repository: `hackathon-project23/hexasphere23`. `main` must stay stable and deployable.

## Branching

- `feature/<area>` — new functionality
- `fix/<area>` — bug fixes
- `chore/<area>` — tooling, docs, maintenance
- Keep branches short-lived and rebase on `main` before opening a PR.

## Commit rules

- Small, coherent commits with imperative messages.
- Explain the why in the body when the change is non-obvious.
- Never commit secrets, `.env` files, local databases, build output, caches, or dependencies.
- Verify `git status` before committing.

## Pull requests

Include:
- What changed and why.
- How it was tested (commands and results).
- Deployment or cost impact.
- Screenshots for UI changes.
- Linked issue/requirement when available.

Do not force-push shared branches. Do not overwrite teammates' work.

## Repository hygiene

- Maintain `.gitignore` before adding a stack.
- Keep `README.md` setup instructions current.
- Add CI that runs install, build, and tests on pull requests.
- Enable branch protection on `main` when the team is ready.

## Validation checklist

- [ ] Branch name follows the convention.
- [ ] Commits contain no secrets or generated artifacts.
- [ ] PR description includes test evidence.
- [ ] CI passes.
- [ ] Memory/status updated.
