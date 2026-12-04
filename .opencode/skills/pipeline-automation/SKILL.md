---
name: Pipeline Automation
description: Operate the Hexasphere23 CI/CD pipeline. Use when a PR needs review, checks fail, a deploy needs verification, monitoring reports an incident, or the team status report must be regenerated.
---

# Pipeline Automation

Read `docs/AUTOMATION.md` first — it is the authoritative pipeline design.
Never fabricate a check, deploy, or health result.

## On an incoming pull request

1. `gh pr view <n> --json files,commits,reviews,statusCheckRollup`
2. Classify the change: feature, fix, tooling, docs, dependency, security-boundary.
3. Read the diff of changed files, not just the titles.
4. Confirm CI and Security both ran on the head SHA. A missing run is not a pass.
5. Check for: committed secrets, `.env` files, dependency changes, breaking API changes,
   schema migrations, and whether tests cover the new behaviour.
6. Detect conflicts with `main` (`gh pr view <n> --json mergeable`).
7. Post a review with findings and a merge recommendation.

## Merge policy

- Merge only when every required check on the head SHA is green.
- Never force-push a shared branch.
- Never discard or overwrite a teammate's commits.
- If branch protection is unavailable (private free plan), the reviewer enforces the gate:
  state explicitly in the PR that checks were read and are green before merging.

## On a failed check

1. Pull the failing job log: `gh run view <run-id> --log-failed`.
2. Identify the root cause. Collect evidence before changing anything.
3. Reproduce locally with the same command the workflow uses.
4. Fix the cause, not the symptom. Do not disable or skip a test to go green.
5. Re-run and confirm.
6. **Stop after two attempts.** Escalate with logs rather than looping.

## On a deploy

1. Confirm the merge landed on `main` and CI passed on that commit.
2. Confirm the platform deploy started for that commit (Render / Cloudflare).
3. Wait for a terminal status. "Triggered" is not "deployed".
4. Verify the health endpoint and the critical journey.
5. Report the live URL, the commit, and the deploy status.

## On a monitoring issue

1. Read the issue body for the failing endpoint and run link.
2. Fetch the workflow log and the platform log for the same window.
3. Determine whether it is deploy-related, configuration, dependency, or upstream.
4. Fix on a branch, verify, and let the monitor close the issue on recovery.

## Status reporting

- Regenerate from platform data only (`status-report.yml`).
- Unconfigured sources are reported as "not configured", never as zero or green.
- Update `docs/STATUS.md` when a blocker is cleared or added.
