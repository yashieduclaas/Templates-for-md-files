---
mode: agent
description: Generate a Prisma schema update and migration for a new or modified database entity
tools:
  - codebase
  - file
  - terminal
---

# Prompt: Create Database Migration

## Task

Generate the Prisma schema changes and migration for the database entities described below.

## Context References

Before generating code, read these files:
- [`docs/database/schema.md`](../../docs/database/schema.md) — existing schema and conventions
- [`docs/architecture/boundaries.md`](../../docs/architecture/boundaries.md) — data access rules
- `prisma/schema.prisma` — current Prisma schema
- The feature document for the feature requiring this migration

## Input

Provide the following details when using this prompt:

- **Feature document**: [e.g., `docs/features/create-ticket.md`]
- **Migration name**: [e.g., `create_tickets_table`]
- **Entities to create or modify**: [list from feature doc's database impact section]
- **New columns**: [with types, nullability, and defaults]
- **New indexes**: [list columns that need indexes and reason]
- **New relationships**: [FK references and cardinality]

## Constraints

- All new models must have `id String @id @default(uuid())`.
- All new models must have `createdAt DateTime @default(now())` and `updatedAt DateTime @updatedAt`.
- Enum values use `SCREAMING_SNAKE_CASE`.
- Table names use `@@map("snake_case_plural")`.
- New indexes must be justified by query patterns — do not add indexes speculatively.
- Do not alter existing column types in a single migration — use a two-step migration for destructive changes.
- After schema edit, generate the migration with the correct Prisma command.

## Output

1. Show the diff to `prisma/schema.prisma` with the new model(s) or modifications.
2. Show the command to generate the migration:
   ```bash
   pnpm db:migrate:dev --name <migration-name>
   ```
3. Show the generated SQL migration file path.
4. Update `docs/database/schema.md` to reflect the new entity.

## Validation Commands

```bash
pnpm db:migrate:dev --name <migration-name>
pnpm type-check
```

Verify the Prisma client regenerates without errors and `type-check` passes after migration.
