---
name: Security Review
description: Review Hexasphere23 for security issues. Use for authentication, authorization, input validation, secrets handling, dependency risk, headers, logging, and pre-release security checks.
---

# Security Review

Review changes against the project's security boundaries. Record findings with severity and a
concrete fix. Never demonstrate an exploit against production.

## Checklist

### Secrets and configuration
- [ ] No secrets, tokens, or keys in source, docs, logs, or client bundles.
- [ ] Environment variable names documented; values only in host configuration.
- [ ] `.gitignore` covers `.env*`, local databases, and build output.

### Authentication and authorization
- [ ] Protected routes enforce auth on the server.
- [ ] Object-level authorization prevents cross-account access (IDOR).
- [ ] Sessions are httpOnly, secure, sameSite where cookies are used.
- [ ] Password/token handling uses a vetted library, not custom crypto.

### Input and output
- [ ] All external input validated and length-limited.
- [ ] Queries parameterized; no SQL/command injection.
- [ ] Output encoded; no XSS via HTML or attributes.
- [ ] File uploads restricted by type, size, and storage location.
- [ ] SSRF protections on user-supplied URLs.

### Transport and headers
- [ ] HTTPS enforced; secure cookies.
- [ ] Reasonable CSP, HSTS, frame, and content-type protections.

### Dependencies and operations
- [ ] Dependencies reviewed and reasonably maintained.
- [ ] Rate limiting on sensitive endpoints.
- [ ] Errors do not leak internals.
- [ ] Logs exclude secrets and personal data.

## Reporting

For each finding: location, impact, severity, evidence, and recommended fix. Do not fix
security-boundary changes without approval.
