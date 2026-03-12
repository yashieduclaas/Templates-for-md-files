# AI_CONTEXT.md — Master AI Orientation Document

> **Purpose**: This is the primary context file for GitHub Copilot and ChatGPT operating in this repository.
> Read this file before generating any code, prompts, or plans. All other documentation is accessible
> via the links in this file.

---

## Project Overview

**Project Name**: SupportDesk — Customer Support Ticket Management System

**Domain**: B2B SaaS — Internal and external customer support tooling.

**Summary**: SupportDesk allows support agents to create, triage, assign, escalate, and resolve
customer support tickets. It integrates with a customer identity service, a notification service,
and a reporting pipeline.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 (LTS) |
| Language | TypeScript 5 (strict mode) |
| Web Framework | Express 4 |
| ORM | Prisma 5 |
| Database | PostgreSQL 15 |
| Cache | Redis 7 |
| Auth | JWT (RS256) via internal AuthService |
| Testing | Vitest + Supertest |
| Linting | ESLint + Prettier |
| CI | GitHub Actions |
| Container | Docker + Docker Compose |
| Package Manager | pnpm |

---

## Architecture Layers

The system follows a strict layered architecture. See [`docs/architecture/boundaries.md`](docs/architecture/boundaries.md) for full rules.

```
HTTP Request
    ↓
[ Controller ]       ← Validates input, calls service, returns HTTP response
    ↓
[ Service ]          ← Orchestrates business logic, calls repositories and external clients
    ↓
[ Repository ]       ← All database access via Prisma (no raw SQL in services)
    ↓
[ Database ]         ← PostgreSQL accessed only via Prisma ORM
```

**Cross-cutting concerns**:
- Authentication: `src/middleware/auth.middleware.ts`
- Error handling: `src/middleware/error.middleware.ts`
- Logging: `src/lib/logger.ts` (structured JSON via Pino)
- Validation: Zod schemas in `src/<module>/schemas/`

---

## Module Structure

```
src/
  tickets/
    tickets.controller.ts
    tickets.service.ts
    tickets.repository.ts
    tickets.routes.ts
    schemas/
      create-ticket.schema.ts
      update-ticket.schema.ts
    __tests__/
      tickets.controller.test.ts
      tickets.service.test.ts
  agents/
    agents.service.ts
    agents.repository.ts
  notifications/
    notifications.client.ts
  middleware/
    auth.middleware.ts
    error.middleware.ts
    validate.middleware.ts
  lib/
    logger.ts
    prisma.ts
    redis.ts
  types/
    index.ts
prisma/
  schema.prisma
  migrations/
docs/
  features/
  architecture/
  api/
  database/
  standards/
  ai-governance/
.github/
  copilot-instructions.md
  prompts/
```

---

## Core Development Rules

1. **Never bypass the repository layer.** Services must not use `prisma` directly. Import repository functions only.
2. **All input must be validated.** Use Zod schemas via `validate.middleware.ts` on every route.
3. **All errors must propagate via `AppError`.** Do not throw raw `Error` objects in services. Use `src/lib/errors.ts`.
4. **No business logic in controllers.** Controllers validate, delegate to services, and return responses.
5. **Every new module requires tests.** Minimum coverage: controller (happy path + validation errors), service (all branches), repository (happy path).
6. **Use `async/await` throughout.** No callbacks or `.then()` chains.
7. **Return typed responses.** All API responses must conform to types in `src/types/index.ts`.
8. **Follow naming conventions.** See [`docs/standards/coding-standards.md`](docs/standards/coding-standards.md).

---

## Validation Commands

```bash
# Install dependencies
pnpm install

# Run all tests
pnpm test

# Run tests with coverage
pnpm test:coverage

# Lint
pnpm lint

# Type check
pnpm type-check

# Build
pnpm build

# Start development server
pnpm dev

# Run database migrations
pnpm db:migrate

# Seed database
pnpm db:seed
```

---

## Key Documentation References

| Document | Path |
|---|---|
| System Architecture | [`docs/architecture/system-overview.md`](docs/architecture/system-overview.md) |
| Architecture Boundaries | [`docs/architecture/boundaries.md`](docs/architecture/boundaries.md) |
| API Request/Response Models | [`docs/api/request-response-models.md`](docs/api/request-response-models.md) |
| Database Schema | [`docs/database/schema.md`](docs/database/schema.md) |
| Coding Standards | [`docs/standards/coding-standards.md`](docs/standards/coding-standards.md) |
| Copilot Instructions | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) |
| Prompt Library | [`.github/prompts/`](.github/prompts/) |
| ChatGPT Controller Prompt | [`docs/ai-governance/prompt-registry/chatgpt/controller-system-prompt.md`](docs/ai-governance/prompt-registry/chatgpt/controller-system-prompt.md) |

---

## AI Workflow Summary

```
Human Developer
    ↓
ChatGPT (reads docs → generates feature plan → generates Copilot prompts)
    ↓
GitHub Copilot (executes prompts → generates code in VS Code)
    ↓
Developer (validates output → runs tests → commits)
```

- **ChatGPT never writes production code directly.**
- **Copilot never makes architectural decisions.**
- **The developer always reviews and validates Copilot output before committing.**
