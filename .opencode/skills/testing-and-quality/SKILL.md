---
name: Testing and Quality
description: Plan and execute Hexasphere23 testing. Use for unit, integration, API, frontend, database, security, and end-to-end tests, build verification, and release quality gates.
---

# Testing and Quality

Never report a test as passing unless it was actually executed and the result was observed.

## Test layers

| Layer | Scope | When |
| --- | --- | --- |
| Unit | Pure logic, validation, formatting | Every change |
| Integration | API handlers, data access, external adapters | Every endpoint change |
| Frontend | Components, forms, state transitions | Every UI change |
| E2E | Critical user journeys | Before merge/deploy |
| Security | Authz, input handling, dependency checks | Before release |
| Smoke | Live health and critical path | After deploy |

## Workflow

1. Read the acceptance criteria and API contract.
2. List the critical journeys and failure cases.
3. Add or update tests with the implementation.
4. Run the narrowest relevant suite first, then the full suite.
5. Record exact commands and results in the handover.
6. Investigate failures; do not retry blindly or skip tests to make the build green.
7. Update `docs/STATUS.md` with verification status.

## Quality gates

- [ ] Build succeeds.
- [ ] Unit and integration suites pass.
- [ ] Critical E2E journeys pass.
- [ ] No secrets in fixtures or logs.
- [ ] Failure paths are covered.
- [ ] Test commands documented for the team.
