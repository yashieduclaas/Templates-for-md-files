# Coding Standards

> **Document type**: Engineering Standards — Enforced
> **Scope**: All TypeScript source files in `src/`
> **Consumed by**: GitHub Copilot, ChatGPT Controller, All Developers, Code Review

---

## Language Rules

### TypeScript

- **Strict mode is required.** `tsconfig.json` has `"strict": true`. Do not use `// @ts-ignore` or `any`.
- **Explicit return types on all exported functions.** Internal helpers may omit if obvious.
- **No `var`.** Use `const` by default; use `let` only when reassignment is necessary.
- **No implicit `undefined` returns.** Functions that can return nothing must declare `: void`.
- **Enums**: Use `string` enums or union types — not numeric enums.
- **Imports**: Use named imports. Do not use `import * as X`.
- **No barrel files** (`index.ts` re-exports) inside feature modules — import directly from source files.

```typescript
// ✅ CORRECT
import { TicketsService } from '../tickets/tickets.service';

// ❌ FORBIDDEN
import { TicketsService } from '../tickets';
```

---

## Naming Conventions

| Entity | Convention | Example |
|---|---|---|
| Files | `kebab-case.ts` | `tickets.service.ts` |
| Classes | `PascalCase` | `TicketsService` |
| Functions | `camelCase` | `createTicket` |
| Variables | `camelCase` | `ticketId` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_DESCRIPTION_LENGTH` |
| Types / Interfaces | `PascalCase` | `CreateTicketDto` |
| Enums | `PascalCase` (type), `SCREAMING_SNAKE_CASE` (values) | `TicketPriority.HIGH` |
| Zod schemas | `camelCase` + `Schema` suffix | `createTicketSchema` |
| Database columns | `snake_case` (Prisma maps these) | `created_at` → `createdAt` |

---

## Architecture Rules

### Controller pattern

```typescript
// src/tickets/tickets.controller.ts

export class TicketsController {
  constructor(private readonly ticketsService: TicketsService) {}

  async createTicket(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const ticket = await this.ticketsService.createTicket(
        req.body as CreateTicketDto,
        req.user.id,  // injected by auth middleware
      );
      res.status(201).json(successResponse(ticket));
    } catch (error) {
      next(error);
    }
  }
}
```

Rules:
- Controller receives `req`, calls service with typed DTO, returns `successResponse(data)`.
- Errors are passed to `next(error)` — never caught and formatted in the controller.
- `req.user.id` is always sourced from JWT middleware — **never from `req.body`**.

---

### Service pattern

```typescript
// src/tickets/tickets.service.ts

export class TicketsService {
  constructor(
    private readonly ticketsRepository: TicketsRepository,
    private readonly agentsRepository: AgentsRepository,
    private readonly notificationsClient: NotificationsClient,
  ) {}

  async createTicket(dto: CreateTicketDto, createdById: string): Promise<Ticket> {
    if (dto.agentId) {
      const agent = await this.agentsRepository.findById(dto.agentId);
      if (!agent) {
        throw new AppError('AGENT_NOT_FOUND', 'Agent not found', 422);
      }
    }

    const ticket = await this.ticketsRepository.create({ ...dto, createdById });

    // Fire and forget — errors are logged, not re-thrown
    this.notificationsClient
      .sendTicketCreatedEvent(ticket.id)
      .catch((err) => logger.error({ err }, 'Failed to send ticket created notification'));

    return ticket;
  }
}
```

Rules:
- Services contain all business logic.
- Services throw `AppError` — never raw `Error`.
- Fire-and-forget calls must catch and log errors; do not `await` unless result is needed.
- Services are framework-agnostic: no Express imports.

---

### Repository pattern

```typescript
// src/tickets/tickets.repository.ts

export class TicketsRepository {
  constructor(private readonly prisma: PrismaClient) {}

  async create(data: CreateTicketData): Promise<Ticket> {
    return this.prisma.ticket.create({ data });
  }

  async findById(id: string): Promise<Ticket | null> {
    return this.prisma.ticket.findUnique({ where: { id } });
  }
}
```

Rules:
- Repositories contain Prisma queries only.
- Never throw domain errors in repositories — let Prisma errors propagate to the service.
- All methods return typed Prisma models or `null`.
- Use `select` to limit returned fields where performance matters.

---

## Error Handling

### AppError class

```typescript
// src/lib/errors.ts

export class AppError extends Error {
  constructor(
    public readonly code: string,
    message: string,
    public readonly statusCode: number = 500,
    public readonly details?: unknown[],
  ) {
    super(message);
    this.name = 'AppError';
  }
}
```

### Rules

- **Only throw `AppError`.** Never `throw new Error(...)` in application code.
- **Error middleware formats and sends the response.** Nothing else does.
- **Log errors at service boundaries**, not at every catch.
- **Do not swallow errors.** Every `catch` must either re-throw or log.

---

## Validation

- All request bodies are validated via Zod schemas.
- Schemas live in `src/<module>/schemas/<action>-<entity>.schema.ts`.
- Apply `validateMiddleware(schema)` to routes — do not validate manually in controllers.

```typescript
// src/tickets/schemas/create-ticket.schema.ts
import { z } from 'zod';

export const createTicketSchema = z.object({
  title: z.string().min(3).max(255),
  description: z.string().max(5000).optional(),
  priority: z.enum(['LOW', 'MEDIUM', 'HIGH', 'CRITICAL']).default('MEDIUM'),
  category: z.string().min(2).max(100),
  agentId: z.string().uuid().optional(),
});

export type CreateTicketDto = z.infer<typeof createTicketSchema>;
```

---

## Testing Conventions

### Test file location

Unit tests live in `src/<module>/__tests__/<module>.<layer>.test.ts`.

### Test naming

```typescript
describe('TicketsService', () => {
  describe('createTicket', () => {
    it('should create and return a ticket when given valid input', async () => { ... });
    it('should throw AppError with code AGENT_NOT_FOUND when agentId does not exist', async () => { ... });
    it('should set createdById from parameter, not from dto', async () => { ... });
  });
});
```

Pattern: `should <expected result> when <condition>`.

### Mock structure

- Controller tests: mock `Service` entirely via `vi.mock`.
- Service tests: mock `Repository` and `Clients`.
- Use `vi.fn()` for individual method mocks — do not use `jest.fn()`.

### Coverage requirements

| Layer | Minimum coverage |
|---|---|
| Controller | 90% branches |
| Service | 95% branches |
| Repository | 80% lines |
| Shared lib | 85% lines |

---

## Response Helpers

Always use these helpers from `src/lib/response.ts`:

```typescript
// Success
res.status(201).json(successResponse(data));

// Paginated
res.status(200).json(paginatedResponse(items, total, page, limit));
```

Never construct response envelopes manually.
