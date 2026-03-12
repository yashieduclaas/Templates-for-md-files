# API Request & Response Models

> **Document type**: API Contract Reference
> **Format**: REST / JSON
> **Base URL**: `/api/v1`
> **Auth**: All endpoints (unless marked public) require `Authorization: Bearer <JWT>` header
> **Consumed by**: GitHub Copilot, ChatGPT Controller, Frontend Teams, QA

---

## Response Envelope

All API responses are wrapped in a standard envelope:

### Success envelope

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO8601"
  }
}
```

### Error envelope

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": [ ... ]
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO8601"
  }
}
```

---

## Standard Status Codes

| Code | Meaning | When used |
|---|---|---|
| `200` | OK | Successful read or update |
| `201` | Created | Successful resource creation |
| `204` | No Content | Successful delete |
| `400` | Bad Request | Input validation failure (Zod errors) |
| `401` | Unauthorized | Missing or invalid JWT |
| `403` | Forbidden | Authenticated but insufficient permissions |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Duplicate resource or state conflict |
| `422` | Unprocessable Entity | Business rule violation (valid input, invalid state) |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unhandled server error |

---

## Tickets Endpoints

### POST /api/v1/tickets — Create Ticket

**Auth**: Required

**Request body**:

```json
{
  "title": "Login page crashes on Safari",
  "description": "When a user clicks the login button on Safari 17, the page crashes with a console error. Steps to reproduce: ...",
  "priority": "HIGH",
  "category": "BUG",
  "agentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Request schema** (`src/tickets/schemas/create-ticket.schema.ts`):

| Field | Type | Required | Constraints |
|---|---|---|---|
| `title` | `string` | Yes | Min 3, max 255 characters |
| `description` | `string` | No | Max 5000 characters |
| `priority` | `enum` | No | `LOW` \| `MEDIUM` \| `HIGH` \| `CRITICAL` — default: `MEDIUM` |
| `category` | `string` | Yes | Min 2, max 100 characters |
| `agentId` | `uuid` | No | Must exist in `agents` table if provided |

**Response `201 Created`**:

```json
{
  "success": true,
  "data": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Login page crashes on Safari",
    "description": "When a user clicks the login button on Safari 17...",
    "priority": "HIGH",
    "status": "OPEN",
    "category": "BUG",
    "agentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "createdById": "user-uuid-from-jwt",
    "createdAt": "2025-01-15T10:30:00.000Z",
    "updatedAt": "2025-01-15T10:30:00.000Z"
  },
  "meta": {
    "requestId": "req-uuid",
    "timestamp": "2025-01-15T10:30:00.000Z"
  }
}
```

**Error responses**:

| Scenario | Status | `error.code` |
|---|---|---|
| Missing `title` | `400` | `VALIDATION_ERROR` |
| `description` > 5000 chars | `400` | `VALIDATION_ERROR` |
| Invalid `priority` value | `400` | `VALIDATION_ERROR` |
| `agentId` not found | `422` | `AGENT_NOT_FOUND` |
| Missing/invalid JWT | `401` | `UNAUTHORIZED` |
| Rate limit exceeded | `429` | `RATE_LIMIT_EXCEEDED` |

---

### GET /api/v1/tickets/:id — Get Ticket by ID

**Auth**: Required

**Path parameters**:

| Parameter | Type | Description |
|---|---|---|
| `id` | `uuid` | Ticket ID |

**Response `200 OK`**:

```json
{
  "success": true,
  "data": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Login page crashes on Safari",
    "description": "...",
    "priority": "HIGH",
    "status": "OPEN",
    "category": "BUG",
    "agentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "agent": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Jane Smith",
      "email": "jane@example.com"
    },
    "createdById": "user-uuid",
    "createdAt": "2025-01-15T10:30:00.000Z",
    "updatedAt": "2025-01-15T10:30:00.000Z"
  },
  "meta": { ... }
}
```

**Error responses**:

| Scenario | Status | `error.code` |
|---|---|---|
| Ticket not found | `404` | `TICKET_NOT_FOUND` |

---

### GET /api/v1/tickets — List Tickets

**Auth**: Required

**Query parameters**:

| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | `enum` | — | Filter by `OPEN` \| `IN_PROGRESS` \| `RESOLVED` \| `CLOSED` |
| `priority` | `enum` | — | Filter by priority level |
| `agentId` | `uuid` | — | Filter by assigned agent |
| `page` | `integer` | `1` | Page number |
| `limit` | `integer` | `20` | Items per page (max 100) |

**Response `200 OK`**:

```json
{
  "success": true,
  "data": {
    "items": [ ... ],
    "total": 143,
    "page": 1,
    "limit": 20,
    "totalPages": 8
  },
  "meta": { ... }
}
```

---

## Agents Endpoints

### GET /api/v1/agents/:id — Get Agent by ID

**Auth**: Required

**Response `200 OK`**:

```json
{
  "success": true,
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Jane Smith",
    "email": "jane@example.com",
    "isActive": true,
    "createdAt": "2025-01-01T00:00:00.000Z"
  },
  "meta": { ... }
}
```

---

## TypeScript Types

All response types are defined in `src/types/index.ts`. Copilot must use these types
when generating code — do not re-define inline or use `any`.

Key types:

```typescript
// src/types/index.ts

export type ApiResponse<T> = {
  success: true;
  data: T;
  meta: ResponseMeta;
};

export type ApiError = {
  success: false;
  error: {
    code: string;
    message: string;
    details?: unknown[];
  };
  meta: ResponseMeta;
};

export type ResponseMeta = {
  requestId: string;
  timestamp: string;
};

export type PaginatedResponse<T> = {
  items: T[];
  total: number;
  page: number;
  limit: number;
  totalPages: number;
};
```
