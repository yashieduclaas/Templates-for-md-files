# System Architecture Overview

> **Document type**: Architecture Reference
> **Maintained by**: Architecture Team
> **Consumed by**: GitHub Copilot (via `.github/copilot-instructions.md`), ChatGPT Controller, Developers

---

## System Summary

SupportDesk is a multi-tenant B2B SaaS platform exposing a REST API consumed by:

- A React-based web client (separate repository: `supportdesk-web`)
- Mobile clients (iOS and Android — `supportdesk-mobile`)
- Internal administrative tooling

The backend is a **Node.js / TypeScript / Express** monolith with domain modules structured for
future extraction into microservices. All persistence is via **PostgreSQL** through the **Prisma ORM**.

---

## High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                            CLIENT LAYER                                  │
│   React Web App     |     Mobile App     |     Admin Dashboard           │
└────────────────────────────────┬─────────────────────────────────────────┘
                                 │ HTTPS / REST
┌────────────────────────────────▼─────────────────────────────────────────┐
│                          API GATEWAY (Express)                           │
│   Auth Middleware  |  Rate Limiting  |  Request Logging  |  CORS         │
└────────────────────────────────┬─────────────────────────────────────────┘
                                 │
          ┌──────────────────────┼─────────────────────┐
          │                      │                      │
┌─────────▼──────────┐ ┌─────────▼──────────┐ ┌────────▼────────────────┐
│   Tickets Module   │ │   Agents Module    │ │   Auth Module           │
│  Controller        │ │  Controller        │ │  Controller             │
│  Service           │ │  Service           │ │  Service                │
│  Repository        │ │  Repository        │ │  (Delegates to AuthSvc) │
└─────────┬──────────┘ └─────────┬──────────┘ └────────┬────────────────┘
          │                      │                      │
┌─────────▼──────────────────────▼──────────────────────▼────────────────┐
│                          DATA LAYER                                     │
│   Prisma ORM  →  PostgreSQL 15                                          │
│   Redis 7 (session cache, rate limiting, distributed locks)             │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────┐
│                       EXTERNAL SERVICES                                 │
│   NotificationService (internal HTTP API)                               │
│   AuthService (JWT public key provider + user lookup)                   │
│   ReportingPipeline (event sink via message broker)                     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Backend Architecture

### Framework

Express 4 application bootstrapped in `src/app.ts`. Each domain module registers its own
router via `src/<module>/<module>.routes.ts`. The application entry point is `src/server.ts`.

### Request Lifecycle

```
Incoming Request
  → Global Middleware (logging, CORS, body parsing)
  → Auth Middleware (JWT validation, user context injection)
  → Rate Limit Middleware (Redis-backed per user)
  → Route Handler → Controller → Service → Repository
  → Error Middleware (catches AppError, formats response)
  → Response
```

### Module Pattern

Every domain module follows the same internal structure:

```
src/<module>/
  <module>.controller.ts   ← HTTP in/out only. No business logic.
  <module>.service.ts      ← Business logic. Calls repositories.
  <module>.repository.ts   ← Prisma queries only. No business logic.
  <module>.routes.ts       ← Route registration and middleware application.
  schemas/                 ← Zod validation schemas.
  __tests__/               ← Unit and integration tests.
```

### Middleware

| Middleware | File | Purpose |
|---|---|---|
| Authentication | `src/middleware/auth.middleware.ts` | Validates JWT, injects `req.user` |
| Validation | `src/middleware/validate.middleware.ts` | Validates request body against Zod schema |
| Error handler | `src/middleware/error.middleware.ts` | Converts `AppError` to HTTP response |
| Rate limiting | `src/middleware/rate-limit.middleware.ts` | Redis-backed per-user rate limiter |

---

## Frontend Architecture

> Frontend lives in a separate repository (`supportdesk-web`). This document covers the backend API only.

Key integration contracts:
- Frontend authenticates via `/api/v1/auth/login` and stores the JWT in `httpOnly` cookies.
- All API requests include `Authorization: Bearer <token>` or rely on cookie forwarding.
- Frontend expects `application/json` responses conforming to the envelope format in [`docs/api/request-response-models.md`](../api/request-response-models.md).

---

## Database Architecture

- **Database**: PostgreSQL 15
- **ORM**: Prisma 5 — schema defined in `prisma/schema.prisma`
- **Migrations**: managed via `prisma migrate deploy` in CI
- **Connection**: single connection pool via `src/lib/prisma.ts` (singleton)
- **No raw SQL** except in approved migration files

See [`docs/database/schema.md`](../database/schema.md) for entity definitions.

---

## Cache Architecture

- **Redis 7** is used for:
  - Rate limiting counters (TTL-keyed per user per window)
  - Session token revocation list
  - Short-lived result caching (5-minute TTL) for expensive aggregate queries
- Redis client is a singleton in `src/lib/redis.ts`
- No business logic in the Redis client; caching decisions live in services

---

## External Service Interactions

| Service | Type | Client file | Notes |
|---|---|---|---|
| NotificationService | Internal HTTP REST | `src/notifications/notifications.client.ts` | Fire-and-forget with error logging |
| AuthService | Internal HTTP REST | `src/auth/auth.client.ts` | Called only during token validation setup |
| ReportingPipeline | Event sink | `src/reporting/reporting.client.ts` | Async event publish, non-blocking |

**Rule**: External service clients are called only from **service layer files**, never from controllers or repositories.

---

## CI/CD Pipeline

Defined in `.github/workflows/ci.yml`:

1. `pnpm install`
2. `pnpm type-check`
3. `pnpm lint`
4. `pnpm test:coverage` (must pass with ≥80% coverage)
5. `pnpm build`
6. Docker image build and push (on `main` merge only)
7. `prisma migrate deploy` (on staging/production deploy)
