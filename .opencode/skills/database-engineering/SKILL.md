---
name: Database Engineering
description: Design and maintain the Hexasphere23 database. Use for schema design, migrations, constraints, indexes, relationships, tenancy, backups, and query safety.
---

# Database Engineering

Read the data model and tenancy requirements in `docs/PROJECT_MEMORY.md` first.

## Workflow

1. Model entities, relationships, keys, and constraints before writing migrations.
2. Choose the simplest database that fits the requirements and free tier.
3. Write migrations that are reversible and reviewed.
4. Add indexes for real query patterns, not speculatively.
5. Enforce integrity in the database: foreign keys, unique constraints, not-null.
6. Define tenancy isolation rules if multiple accounts share the system.
7. Add seed data only for development; never fabricate production data.
8. Document schema changes and update project memory.

## Safety rules

- Back up or export data before a destructive migration.
- Destructive migrations (drop/rename/type change) require explicit approval.
- Never run production data changes without approval and a rollback plan.
- Never store secrets in plaintext columns without a documented reason.
- Parameterize all queries.

## Validation checklist

- [ ] Schema matches the documented model.
- [ ] Migrations apply cleanly forward and roll back.
- [ ] Constraints and indexes are justified.
- [ ] Tenancy isolation is enforced where required.
- [ ] Backup/restore path is documented.
- [ ] Memory updated.
