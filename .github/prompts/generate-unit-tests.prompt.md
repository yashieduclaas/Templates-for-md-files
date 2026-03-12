---
mode: agent
description: Generate a complete unit test suite for a controller or service file
tools:
  - codebase
  - file
---

# Prompt: Generate Unit Tests

## Task

Generate a complete Vitest unit test suite for the target file specified below,
covering all branches, happy paths, and error cases.

## Context References

Before generating code, read these files:
- [`docs/standards/coding-standards.md`](../../docs/standards/coding-standards.md) — testing conventions and coverage requirements
- The source file to be tested
- The feature document for context on acceptance criteria
- `src/tickets/__tests__/tickets.service.test.ts` — canonical test example

## Input

Provide the following details when using this prompt:

- **Target file**: [e.g., `src/tickets/tickets.service.ts`]
- **Layer**: [Controller | Service | Repository]
- **Feature document**: [e.g., `docs/features/create-ticket.md`]
- **Acceptance criteria to cover**: [list AC numbers from feature doc]

## Constraints

- Use **Vitest** (`vi`, `describe`, `it`, `expect`, `beforeEach`) — not Jest.
- For **Controller tests**: mock the service using `vi.mock`; use `supertest` for HTTP assertions.
- For **Service tests**: mock all repositories and external clients via `vi.fn()`.
- For **Repository tests**: use the test database — do not mock Prisma.
- Each test must be **independent** — no shared mutable state between tests.
- Use `beforeEach` to reset mocks and set up fresh instances.
- Test names follow: `should <expected result> when <condition>`.
- Do not test implementation details — test observable behaviour (return values, thrown errors, calls to mocks).
- Coverage targets: Controller ≥ 90% branches, Service ≥ 95% branches.

## Required Test Cases

For every method under test, generate tests for:

1. Happy path — valid inputs, expected output
2. Each validation/business rule failure (mapped from acceptance criteria)
3. Dependency failures — what happens when a repository or client throws
4. Edge cases — empty lists, null optionals, boundary values

## Output Files

Generate:

1. `src/<module>/__tests__/<module>.<layer>.test.ts`

## Validation Commands

```bash
pnpm test src/<module>/__tests__/<module>.<layer>.test.ts
pnpm test:coverage src/<module>
```

All tests must pass and coverage targets must be met.
