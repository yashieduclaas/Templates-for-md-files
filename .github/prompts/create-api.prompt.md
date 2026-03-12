---
mode: agent
description: Generate a complete Express controller and route registration for a new API endpoint
tools:
  - codebase
  - file
---

# Prompt: Create API Endpoint

## Task

Generate a complete, production-ready Express controller for the endpoint described below,
following all architecture rules and coding standards defined in this repository.

## Context References

Before generating code, read these files:
- [`AI_CONTEXT.md`](../../AI_CONTEXT.md) — project overview and rules
- [`docs/architecture/boundaries.md`](../../docs/architecture/boundaries.md) — layer rules
- [`docs/api/request-response-models.md`](../../docs/api/request-response-models.md) — response envelope and status codes
- [`docs/standards/coding-standards.md`](../../docs/standards/coding-standards.md) — controller pattern
- `src/tickets/tickets.controller.ts` — canonical controller example

## Input

Provide the following details when using this prompt:

- **Module name**: [e.g., `tickets`]
- **HTTP method**: [e.g., `POST`]
- **Route path**: [e.g., `/api/v1/tickets`]
- **Feature document**: [e.g., `docs/features/create-ticket.md`]
- **Request schema file**: [e.g., `src/tickets/schemas/create-ticket.schema.ts`]
- **Service method to call**: [e.g., `ticketsService.createTicket(dto, req.user.id)`]
- **Success status code**: [e.g., `201`]

## Constraints

- The controller class must extend no base class.
- The controller must receive the service via constructor injection.
- The controller must never import Prisma, Redis, or any repository directly.
- Input validation is handled by middleware — do not validate in the controller.
- `req.user.id` is always sourced from `req.user` (injected by auth middleware) — never from `req.body`.
- All errors must be passed to `next(error)` — do not catch and format in the controller.
- Use `successResponse(data)` from `src/lib/response.ts` for all success responses.
- Import types from `src/types/index.ts` — do not define inline.

## Output Files

Generate the following files:

1. `src/<module>/<module>.controller.ts` — the controller class
2. `src/<module>/<module>.routes.ts` — route registration with auth and validate middleware applied
3. Update `src/app.ts` to register the new router (show the diff only)

## Validation Commands

After generating, confirm the following commands pass:

```bash
pnpm type-check
pnpm lint
```
