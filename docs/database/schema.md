. # Database Schema

> **Document type**: Database Reference
> **Database**: PostgreSQL 15
> **ORM**: Prisma 5
> **Schema file**: `prisma/schema.prisma`
> **Consumed by**: GitHub Copilot, ChatGPT Controller, Backend Developers, DBA

---

## Entity Relationship Overview

```
users ──────────────────────────────────────────┐
  │                                              │
  │  (createdById)                               │
  ▼                                              │
tickets ──── (agentId) ──── agents              │
  │                                              │
  └─────────────────────────────────────────────┘
                                         (all entities have createdById → users)
```

---

## Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────

enum TicketPriority {
  LOW
  MEDIUM
  HIGH
  CRITICAL
}

enum TicketStatus {
  OPEN
  IN_PROGRESS
  RESOLVED
  CLOSED
}

// ─────────────────────────────────────────
// MODELS
// ─────────────────────────────────────────

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  tickets   Ticket[] @relation("CreatedByUser")

  @@map("users")
}

model Agent {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  tickets   Ticket[] @relation("AssignedAgent")

  @@map("agents")
}

model Ticket {
  id          String         @id @default(uuid())
  title       String         @db.VarChar(255)
  description String?        @db.Text
  priority    TicketPriority @default(MEDIUM)
  status      TicketStatus   @default(OPEN)
  category    String         @db.VarChar(100)

  agentId     String?
  agent       Agent?         @relation("AssignedAgent", fields: [agentId], references: [id])

  createdById String
  createdBy   User           @relation("CreatedByUser", fields: [createdById], references: [id])

  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  @@index([status])
  @@index([priority])
  @@index([agentId])
  @@index([createdById])
  @@index([createdAt])

  @@map("tickets")
}
```

---

## Entity Descriptions

### `users`

Represents authenticated system users (support agents, admins, reporters).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `email` | `VARCHAR` | Unique, not null | Login identifier |
| `name` | `VARCHAR` | Not null | Display name |
| `isActive` | `BOOLEAN` | Not null, default `true` | Soft-disable flag |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

---

### `agents`

Represents support agents that tickets can be assigned to.
Agents may or may not be `users` (agents can be external or system-managed).

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `name` | `VARCHAR` | Not null | Display name |
| `email` | `VARCHAR` | Unique, not null | Contact email |
| `isActive` | `BOOLEAN` | Not null, default `true` | Only active agents can be assigned tickets |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

---

### `tickets`

Core entity. Represents a support request from creation through resolution.

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `UUID` | PK, not null | Auto-generated |
| `title` | `VARCHAR(255)` | Not null | Required, max 255 chars |
| `description` | `TEXT` | Nullable | Optional, max 5000 chars (app-level) |
| `priority` | `ENUM` | Not null, default `MEDIUM` | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `status` | `ENUM` | Not null, default `OPEN` | `OPEN`, `IN_PROGRESS`, `RESOLVED`, `CLOSED` |
| `category` | `VARCHAR(100)` | Not null | e.g., `BUG`, `BILLING`, `FEATURE_REQUEST` |
| `agentId` | `UUID` | FK → `agents.id`, nullable | Assigned agent; null = unassigned |
| `createdById` | `UUID` | FK → `users.id`, not null | Set from JWT, not user input |
| `createdAt` | `TIMESTAMPTZ` | Not null | Auto-set on insert |
| `updatedAt` | `TIMESTAMPTZ` | Not null | Auto-updated |

**Indexes**:
- `status` — for queue filtering
- `priority` — for priority filtering
- `agentId` — for agent workload queries
- `createdById` — for user history queries
- `createdAt` — for time-range queries

---

## Migration Rules

1. Migration files are generated via `pnpm db:migrate:dev --name <migration-name>`.
2. Never edit a migration file after it has been applied to any environment.
3. All schema changes must go through a new migration.
4. Destructive changes (DROP COLUMN, DROP TABLE) require a separate migration and approval.
5. All migrations must be reviewed before merging to `main`.

---

## Seed Data

Development seed file: `prisma/seed.ts`

```bash
# Reset and reseed local database
pnpm db:reset

# Seed only (database must already have schema)
pnpm db:seed
```

Seed creates:
- 5 `User` records
- 10 `Agent` records
- 50 `Ticket` records with varied statuses and priorities
