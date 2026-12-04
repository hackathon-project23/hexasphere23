---
name: Backend Engineering
description: Implement and review the Hexasphere23 backend/API. Use for endpoint design, validation, authentication, authorization, error handling, logging, rate limiting, and service integration.
---

# Backend Engineering

Read the API contract and data model in `docs/PROJECT_MEMORY.md` before implementing.

## Workflow

1. Define each endpoint: method, path, auth, request schema, response schema, errors.
2. Validate all input at the boundary; reject unknown or malformed fields.
3. Enforce authentication and authorization on the server for every protected action.
4. Implement the handler with explicit error handling and safe status codes.
5. Add structured logging without secrets or personal data.
6. Add rate limiting or abuse protection where the endpoint is exposed.
7. Add unit and integration tests, including unauthorized and invalid-input cases.
8. Provide or update a health endpoint for deployment checks.
9. Update the API contract and `docs/STATUS.md`.

## Rules

- Secrets come from environment variables only; never return them to clients.
- No stack traces or internal identifiers in user-facing errors.
- Parameterize queries; never concatenate SQL.
- Keep handlers thin; put business logic in testable modules.
- External calls need timeouts, retries with backoff where safe, and failure handling.
- Do not add background jobs or queues without an architecture decision.

## Validation checklist

- [ ] Every endpoint documents auth and schemas.
- [ ] Invalid input and unauthorized access are tested.
- [ ] Errors are consistent and safe.
- [ ] Health endpoint responds.
- [ ] Tests executed and build passes.
- [ ] API docs and memory updated.
