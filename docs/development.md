# Development Guide

Biruner has not chosen a final implementation stack yet. This guide documents the expected development direction and constraints for the future codebase.

## Expected Stack

Current recommendation:

```text
Control panel: Next.js + TypeScript
Worker: TypeScript
Database: Postgres
ORM: Drizzle or Prisma
Runner: Go or TypeScript host daemon
Deployment: Docker Compose for control plane
```

The runner may become Go for single-binary distribution and process management. The control plane can stay TypeScript for fast dashboard/API development.

## Local Development Goals

Future local development should support:

```text
pnpm install
pnpm dev
docker compose up -d postgres
biruner-runner start --control-url http://localhost:3000 --token dev-token
```

These commands are placeholders until implementation exists.

## Development Principles

- Keep source adapters separate from scheduling logic.
- Keep runner execution separate from control-plane state management.
- Treat agent execution as unsafe by default.
- Use explicit permissions, not prompt-only safety.
- Make job lifecycle transitions auditable.
- Prefer simple Postgres-backed queue for v0.1.
- Keep SaaS ownership fields possible without forcing full SaaS implementation in v0.1.

## Testing Direction

Expected test layers:

```text
unit tests       source mapping, rule evaluation, job state transitions
integration      Notion adapter, DB queue, runner API
runner tests     CLI detection, process execution, timeout, cancellation
e2e              Notion task -> job -> runner -> status update
security tests   token handling, permission checks, log redaction
```

## Runner Development Notes

Runner implementation should support:

- host install
- automatic AI CLI detection
- heartbeat
- job polling
- process execution
- timeout
- cancellation
- log streaming
- permission enforcement hooks
- workspace preparation
- result reporting

Runner should not require Docker. Docker can be optional later.

