# Architecture Boundaries

> **Document type**: Architecture Rules — Enforced
> **Consumed by**: GitHub Copilot, ChatGPT Controller, Architecture Tests (CI)
> **Violations**: Any code that crosses these boundaries will fail CI via `pnpm arch-test`

---

## Layer Hierarchy

The system enforces a strict top-down dependency flow. Each layer may only import from layers
**below** it. Horizontal imports (same-layer, different module) are allowed only through approved
shared libraries.

```
┌──────────────────────┐
│     Controller       │  Layer 1 — HTTP boundary
├──────────────────────┤
│      Service         │  Layer 2 — Business logic
├──────────────────────┤
│     Repository       │  Layer 3 — Data access
├──────────────────────┤
│   Prisma / Redis     │  Layer 4 — Infrastructure
└──────────────────────┘
```

---

## Allowed Dependencies

| From | May import | Notes |
|---|---|---|
| `Controller` | `Service`, `schemas/*`, `src/types`, `src/lib/errors` | Never imports Repository or Prisma directly |
| `Service` | `Repository`, `src/types`, `src/lib/*`, external `clients/*` | Never imports Controller or Express types |
| `Repository` | `src/lib/prisma`, `src/types`, `src/lib/errors` | Never imports Service or Controller |
| `Middleware` | `src/lib/*`, `src/types` | Never imports domain modules |
| `Clients` (`notifications.client.ts`, etc.) | `src/lib/*`, `src/types` | HTTP wrapper only, no business logic |
| `Routes` | `Controller`, `Middleware` | Wires routes only; no logic |

---

## Forbidden Dependencies

The following imports are **never permitted** and will cause CI failure:

| Forbidden pattern | Reason |
|---|---|
| `Repository` importing `Service` | Breaks single-direction flow; creates circular dependency risk |
| `Repository` importing Prisma client anywhere except `src/lib/prisma.ts` | Prevents multiple client instances and connection leaks |
| `Controller` importing `Repository` directly | Skips business logic and validation layer |
| `Controller` importing `prisma` | Controllers must not touch the database |
| `Service` importing Express (`Request`, `Response`) | Services must be framework-agnostic |
| `Service` importing `prisma` directly | All DB access must go through Repository functions |
| Any module importing from another module's `__tests__/` directory | Tests are not production code |
| Any module importing from `src/middleware` (except `routes`) | Middleware is applied at the router level only |
| External `clients/*` containing business logic | Clients are HTTP wrappers, not services |

---

## Module Boundary Rules

Each domain module (`tickets`, `agents`, `auth`, etc.) is a **bounded context**:

1. A module **does not** import from another module's `service.ts` or `repository.ts` directly.
2. Cross-module data access is performed by calling the target module's **exported service functions** only.
3. Shared types live in `src/types/index.ts`. Domain-specific types live inside their module.
4. Shared utilities (logging, error types, Redis client, Prisma client) live in `src/lib/`.

### Correct cross-module interaction

```typescript
// ✅ CORRECT: TicketsService calls AgentsService to look up an agent
import { AgentsService } from '../agents/agents.service';

// ❌ FORBIDDEN: TicketsService directly accessing AgentsRepository
import { AgentsRepository } from '../agents/agents.repository';
```

---

## Error Handling Boundaries

- All thrown errors must be instances of `AppError` (from `src/lib/errors.ts`).
- The `error.middleware.ts` is the **only** place that converts errors to HTTP responses.
- Services and repositories **never** construct Express `Response` objects.
- Controllers **never** catch errors manually — they propagate to error middleware via `next(err)`.

---

## External Service Boundaries

External service clients (`notifications.client.ts`, `auth.client.ts`, `reporting.client.ts`):

- Are called **only from Service layer files**.
- Must not be imported in Controllers or Repositories.
- Must be thin HTTP wrappers with no business logic.
- Must log errors and not throw unhandled rejections on fire-and-forget calls.

---

## Testing Boundaries

- Unit tests in `__tests__/` directories mock all dependencies one level below the unit under test.
  - Controller tests mock the Service.
  - Service tests mock the Repository and external Clients.
  - Repository tests run against a test database (no mocking of Prisma).
- Integration/E2E tests live in `tests/` at the project root.
- No test file may import production code from another module's test helpers.

---

## Architecture Test Commands

```bash
# Run architecture boundary tests
pnpm arch-test

# Run full CI suite (includes arch tests)
pnpm ci
```

Architecture tests are defined in `tests/architecture/boundaries.test.ts` using
`dependency-cruiser` rules mirroring this document.
