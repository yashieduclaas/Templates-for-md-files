---
mode: agent
description: "[GENERATED] Implement the TicketsController for POST /api/v1/tickets — Task 01 of Create Ticket feature"
generated-by: ChatGPT Controller
feature: create-ticket
task-id: task-01
date: 2025-01-15
---

# Task 01 — Create Ticket Controller

> **Generated prompt.** Do not edit manually.
> Regenerate via ChatGPT Controller if the feature spec changes.
> Feature document: [`docs/features/create-ticket.md`](../../../docs/features/create-ticket.md)

---

## Task Summary

Implement `src/tickets/tickets.controller.ts` — the HTTP controller for the Create Ticket endpoint.

This is **Task 01 of 05** for the `create-ticket` feature. The service and repository
(Tasks 02 and 03) are not yet implemented. The controller must call `this.ticketsService.createTicket()`
and the service will be wired up in a subsequent task.

---

## Context — Read Before Generating

Read the following files before generating any code:

1. [`AI_CONTEXT.md`](../../../AI_CONTEXT.md)
2. [`docs/features/create-ticket.md`](../../../docs/features/create-ticket.md) — acceptance criteria AC-01 through AC-09
3. [`docs/architecture/boundaries.md`](../../../docs/architecture/boundaries.md) — controller rules
4. [`docs/api/request-response-models.md`](../../../docs/api/request-response-models.md) — response envelope and status codes for POST /api/v1/tickets
5. [`docs/standards/coding-standards.md`](../../../docs/standards/coding-standards.md) — controller pattern
6. `src/tickets/schemas/create-ticket.schema.ts` — input DTO type (will be created in this task)

---

## Implementation Instructions

### File 1: `src/tickets/schemas/create-ticket.schema.ts`

Generate a Zod schema that validates the Create Ticket request body:

```
title:       string, required, min 3, max 255 characters
description: string, optional, max 5000 characters
priority:    enum ['LOW', 'MEDIUM', 'HIGH', 'CRITICAL'], optional, default 'MEDIUM'
category:    string, required, min 2, max 100 characters
agentId:     UUID string, optional
```

Export the schema as `createTicketSchema` and the inferred type as `CreateTicketDto`.

---

### File 2: `src/tickets/tickets.controller.ts`

Generate a `TicketsController` class with a single method: `createTicket`.

Requirements:
- Constructor receives `ticketsService: TicketsService` via injection.
- `createTicket(req: Request, res: Response, next: NextFunction): Promise<void>`
  - Calls `this.ticketsService.createTicket(req.body as CreateTicketDto, req.user.id)`.
  - On success: returns `res.status(201).json(successResponse(ticket))`.
  - On error: calls `next(error)` — do not catch and format.
- `req.user.id` is always from `req.user` — never from `req.body`.
- Import `successResponse` from `src/lib/response.ts`.
- Import `CreateTicketDto` from `./schemas/create-ticket.schema`.
- Do not import Prisma, Redis, or any repository.

---

### File 3: `src/tickets/tickets.routes.ts`

Generate the route registration file:

- Create an Express `Router`.
- Register `POST /` with this middleware chain:
  1. `authMiddleware` — from `src/middleware/auth.middleware.ts`
  2. `rateLimitMiddleware` — from `src/middleware/rate-limit.middleware.ts`
  3. `validateMiddleware(createTicketSchema)` — from `src/middleware/validate.middleware.ts`
  4. `ticketsController.createTicket.bind(ticketsController)`
- Export the router as default.

---

### File 4: Update `src/app.ts` (show diff only)

Show only the lines needed to register the tickets router:

```typescript
import ticketsRouter from './tickets/tickets.routes';
// ...
app.use('/api/v1/tickets', ticketsRouter);
```

---

## Constraints

- Do not implement `TicketsService` in this task — it is a stub or future task.
- Do not create `TicketsRepository` in this task.
- Do not write migration files in this task.
- TypeScript strict mode: no `any`, no `// @ts-ignore`.
- All imports must use relative paths within `src/`.
- Follow file naming: `kebab-case.ts`.

---

## Acceptance Criteria Mapped to This Task

| AC | Requirement | Covered by |
|---|---|---|
| AC-01 | Valid payload → `201 Created` + ticket object | Controller `createTicket` method |
| AC-04 | Missing `title` → `400 Bad Request` | `validateMiddleware(createTicketSchema)` |
| AC-05 | `description` > 5000 chars → `400 Bad Request` | `validateMiddleware(createTicketSchema)` |
| AC-08 | No JWT → `401 Unauthorized` | `authMiddleware` |
| AC-09 | Rate limit 60 rpm | `rateLimitMiddleware` |

AC-02, AC-03, AC-06, AC-07 are handled in Tasks 02 (Service) and 03 (Repository).

---

## Validation Commands

Run after generating:

```bash
pnpm type-check
pnpm lint
```

If the service does not exist yet, create a stub to satisfy TypeScript:

```typescript
// src/tickets/tickets.service.ts (STUB — replace in Task 02)
export class TicketsService {
  async createTicket(_dto: unknown, _userId: string): Promise<never> {
    throw new Error('Not implemented');
  }
}
```

---

## Output Summary

| File | Action |
|---|---|
| `src/tickets/schemas/create-ticket.schema.ts` | Create |
| `src/tickets/tickets.controller.ts` | Create |
| `src/tickets/tickets.routes.ts` | Create |
| `src/app.ts` | Modify (show diff) |

---

## Next Task

After this task passes `pnpm type-check` and `pnpm lint`, proceed to:

**Task 02**: `task-02-create-ticket-service.prompt.md`
