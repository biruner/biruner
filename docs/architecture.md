# Architecture

Biruner uses a control-plane and runner architecture.

```text
                 +-------------------+
                 |   Task Source     |
                 |  Notion first     |
                 +---------+---------+
                           |
                           | poll / webhook / sync
                           v
+--------------------------+--------------------------+
|                    Control Plane                    |
|                                                     |
| Dashboard API Scheduler Source Sync Job Queue Policy |
|                                                     |
+--------------------------+--------------------------+
                           ^
                           |
             heartbeat / logs / status / artifacts
                           |
       +-------------------+-------------------+
       |                   |                   |
       v                   v                   v
+-------------+     +-------------+     +-------------+
|  Runner A   |     |  Runner B   |     |  Runner C   |
| local macOS |     |  server     |     |  staging    |
+------+------+     +------+------+     +------+------+
       |                   |                   |
       v                   v                   v
 Agent CLI            Agent CLI            Agent CLI
 Git Repo             Git Repo             Git Repo
```

## Control Plane

The control plane owns durable state and orchestration decisions.

Responsibilities:

- store integrations, source mappings, agent profiles, skills, rules, runner records, tasks, jobs, and run events
- expose the dashboard
- expose API endpoints for runners
- poll or receive events from task sources
- update source task status and result fields
- match jobs to eligible runners
- manage leases and retries
- record logs and artifacts
- enforce global policy before a job is assigned

Suggested processes:

```text
control-web     dashboard + API
control-worker  source sync + scheduling + timeout handling
postgres        durable database and v0.1 queue
```

## Runner

The runner owns actual execution.

Responsibilities:

- register with the control plane using a runner token
- automatically detect and report labels, capabilities, installed AI CLIs, and available models
- poll for jobs
- claim jobs using leases
- prepare workspaces
- run agent adapters
- stream logs and events
- handle cancellation where possible
- report completion or failure

Runners should use outbound connections only:

```text
Runner -> Control Plane API
```

This avoids exposing runner machines to the public internet.

## Queue Model

For v0.1, Postgres can act as the job queue. This keeps deployment simple and avoids Redis as a required dependency.

Important queue features:

- `queued` jobs are available for eligible runners
- `leased` jobs are temporarily assigned to a runner
- `leaseExpiresAt` prevents lost jobs when a runner dies
- `attempt` tracks retries
- `maxAttempts` prevents infinite retry loops

## Runner Matching

Jobs are matched to runners using labels and capabilities.

Example runner:

```json
{
  "name": "macbook-local",
  "labels": ["local", "macos", "node", "backend"],
  "capabilities": ["git", "node", "codex-cli", "claude-code"],
  "agentCLIs": ["codex", "claude-code"],
  "models": {
    "codex": ["gpt-5-codex", "gpt-5"],
    "claude-code": ["claude-sonnet-4", "claude-opus-4.1"]
  }
}
```

Example agent selector:

```json
{
  "labels": ["node", "backend"],
  "capabilities": ["git", "codex-cli"],
  "cli": "codex",
  "model": "gpt-5-codex"
}
```

The runner is eligible only when it satisfies the selector.

## Communication API

Minimum runner API:

```text
POST /api/runners/register
POST /api/runners/heartbeat
POST /api/runners/jobs/next
POST /api/jobs/:id/events
POST /api/jobs/:id/logs
POST /api/jobs/:id/complete
POST /api/jobs/:id/fail
```

Polling should be used for v0.1. WebSocket log streaming can come later.

## Suggested Tech Stack

Recommended v0.1 stack:

```text
Control panel: Next.js + TypeScript
Worker: TypeScript
Database: Postgres
ORM: Drizzle or Prisma
Runner: Go or TypeScript host-installed daemon. Go is better for single-binary distribution.
Deployment: Docker Compose for control plane, host install for runner.
```

Go is attractive for the runner long-term because it is easy to distribute as a single binary and handles process management well. TypeScript is faster for initial iteration across the whole system.
