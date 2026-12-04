---
name: Production Readiness
description: Assess whether Hexasphere23 is ready for production or a judged demo. Use for go-live reviews covering security, reliability, observability, cost, documentation, and rollback.
---

# Production Readiness

Run this before exposing the app to judges, users, or the public.

## Go-live checklist

### Functionality
- [ ] MVP requirements implemented and demoable end to end.
- [ ] Critical journeys tested on the deployed environment.
- [ ] Empty, loading, error, and unauthorized states behave correctly.

### Security
- [ ] Server-side auth and authorization enforced.
- [ ] Inputs validated; outputs encoded.
- [ ] Secrets only in host configuration; none in source or logs.
- [ ] Dependencies reviewed; no known critical vulnerabilities ignored.

### Reliability
- [ ] Health endpoint responds.
- [ ] Errors handled; no crash loops or unhandled rejections.
- [ ] Timeouts and retries on external calls.
- [ ] Rate limiting where abuse is plausible.

### Observability
- [ ] Structured logs available in Render/Cloudflare.
- [ ] Key failures are diagnosable without exposing secrets.
- [ ] Deploy status and version are visible.

### Data
- [ ] Migrations applied and reversible.
- [ ] Backup/export path documented.
- [ ] No production data changes without approval.

### Cost
- [ ] All services on free tier or explicitly approved.
- [ ] No paid domains, add-ons, or models enabled.
- [ ] Usage limits understood.

### Operations
- [ ] README setup and deployment steps current.
- [ ] Environment variable names documented.
- [ ] Rollback target known.
- [ ] `docs/STATUS.md` updated.

## Reporting

State each item as pass, fail, or not applicable, with evidence. Do not mark pass without
verification.
