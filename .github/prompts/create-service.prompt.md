---
mode: agent
description: Generate a complete service class with business logic for a domain module
tools:
  - codebase
  - file
---

# Prompt: Create Service

## Task

Generate a complete, production-ready service class implementing the business logic
for the feature described below.

## Context References

Before generating code, read these files:
- [`AI_CONTEXT.md`](../../AI_CONTEXT.md) — project overview and rules
- [`docs/architecture/boundaries.md`](../../docs/architecture/boundaries.md) — service layer rules
- [`docs/standards/coding-standards.md`](../../docs/standards/coding-standards.md) — service pattern
- `src/tickets/tickets.service.ts` — canonical service example
- The feature document for the feature being implemented

## Input

Provide the following details when using this prompt:

- **Module name**: [e.g., `tickets`]
- **Feature document**: [e.g., `docs/features/create-ticket.md`]
- **Service method name**: [e.g., `createTicket`]
- **Input DTO type**: [e.g., `CreateTicketDto`]
- **Return type**: [e.g., `Promise<Ticket>`]
- **Repositories required**: [e.g., `TicketsRepository`, `AgentsRepository`]
- **External clients required**: [e.g., `NotificationsClient`]
- **Business rules to enforce**: [list from the feature doc acceptance criteria]

## Constraints

- Services must not import Express types (`Request`, `Response`, `NextFunction`).
- Services must not import or use Prisma directly — only call repository methods.
- External service clients must only be called with fire-and-forget pattern for side-effects:
  `client.method().catch((err) => logger.error({ err }, 'message'))`.
- All business rule violations must throw `AppError` with a descriptive `code` string and appropriate HTTP status code.
- The service class receives all dependencies via constructor injection.
- Use `async/await` — no `.then()` chains.
- Type all parameters and return values explicitly.

## Output Files

Generate:

1. `src/<module>/<module>.service.ts` — the service class

## Validation Commands

```bash
pnpm type-check
pnpm lint
pnpm test src/<module>/__tests__/<module>.service.test.ts
```
