# Data Model

This document describes the initial database model for Biruner.

## Core Tables

```text
integrations
organizations
users
memberships
notion_sources
source_connections
source_mappings
repos
agent_profiles
agent_rules
skills
agent_profile_skills
runners
tasks
jobs
job_events
job_logs
artifacts
secrets
usage_events
audit_events
```

## SaaS-Aware Ownership

Biruner v0.1 can run as a single-admin self-hosted app, but records should be easy to scope to an organization later.

Recommended ownership fields on most tables:

```text
organizationId nullable in v0.1
createdByUserId nullable in v0.1
```

This keeps the self-hosted MVP simple while avoiding a future rewrite for SaaS.

## Organization

```ts
type Organization = {
  id: string
  name: string
  slug: string
  plan: "self_hosted" | "free" | "team" | "enterprise"
  createdAt: Date
  updatedAt: Date
}
```

## User and Membership

```ts
type User = {
  id: string
  email: string
  name?: string
  createdAt: Date
  updatedAt: Date
}

type Membership = {
  id: string
  organizationId: string
  userId: string
  role: "owner" | "admin" | "member" | "viewer"
  createdAt: Date
}
```

## Integration

Stores external service integration config.

```ts
type Integration = {
  id: string
  type: "notion" | "github_issues" | "linear" | "jira" | "gitlab"
  name: string
  configEncrypted: string
  enabled: boolean
  createdAt: Date
  updatedAt: Date
}
```

## Notion Source

Stores database-specific Notion mapping. This is the first concrete source adapter model. Long-term, common fields should move into `source_connections` and `source_mappings`.

```ts
type NotionSource = {
  id: string
  integrationId: string
  databaseId: string
  name: string
  fieldMapping: Record<string, string>
  triggerConfig: Record<string, unknown>
  lastSyncedAt?: Date
  enabled: boolean
}
```

## Repo

```ts
type Repo = {
  id: string
  name: string
  url?: string
  localPath?: string
  defaultBranch: string
  workspaceMode: "local_path" | "clone_per_job"
  enabled: boolean
}
```

## Agent Profile

```ts
type AgentProfile = {
  id: string
  organizationId?: string
  name: string
  cli: "codex" | "claude-code" | "aider" | "cursor-agent" | "gemini" | "custom"
  model?: string
  adapter: "generic-cli" | "codex-cli" | "claude-code" | "aider" | "custom-docker"
  command: string
  args: string[]
  instruction: string
  permissions: Record<string, unknown>
  rules: Record<string, unknown>
  runnerSelector: Record<string, unknown>
  timeoutSeconds: number
  enabled: boolean
}
```

## Runner

```ts
type Runner = {
  id: string
  organizationId?: string
  name: string
  tokenHash: string
  labels: string[]
  capabilities: string[]
  agentCLIs: Array<{
    id: string
    binary?: string
    version?: string
    status: "available" | "missing" | "unauthenticated" | "error"
    models?: string[]
    modelsUnknown?: boolean
    defaultModel?: string
  }>
  runnerType: "self_hosted" | "hosted_shared" | "hosted_dedicated"
  status: "online" | "offline" | "disabled"
  lastSeenAt?: Date
  activeJobId?: string
  enabled: boolean
}
```

## Task

```ts
type Task = {
  id: string
  source: "notion" | "github_issues" | "linear" | "jira"
  externalId: string
  title: string
  body?: string
  status: "imported" | "ready" | "queued" | "running" | "review" | "done" | "failed" | "blocked" | "cancelled"
  agentProfileId?: string
  repoId?: string
  metadata: Record<string, unknown>
  createdAt: Date
  updatedAt: Date
}
```

## Job

```ts
type Job = {
  id: string
  taskId: string
  runnerId?: string
  status: "queued" | "leased" | "preparing" | "running" | "verifying" | "succeeded" | "failed" | "cancelled" | "expired"
  attempt: number
  maxAttempts: number
  leaseExpiresAt?: Date
  payload: Record<string, unknown>
  failureCode?: string
  failureMessage?: string
  startedAt?: Date
  finishedAt?: Date
  createdAt: Date
  updatedAt: Date
}
```

## Job Event

```ts
type JobEvent = {
  id: string
  jobId: string
  type: string
  message?: string
  data?: Record<string, unknown>
  createdAt: Date
}
```

## Artifact

```ts
type Artifact = {
  id: string
  jobId: string
  type: "log" | "patch" | "summary" | "pr" | "file"
  name: string
  url?: string
  path?: string
  metadata: Record<string, unknown>
  createdAt: Date
}
```

## Usage Event

Usage events support future SaaS billing and runner cost tracking.

```ts
type UsageEvent = {
  id: string
  organizationId?: string
  jobId?: string
  runnerId?: string
  type: "runner_minutes" | "job_started" | "job_completed" | "log_storage" | "artifact_storage"
  quantity: number
  metadata: Record<string, unknown>
  createdAt: Date
}
```

## Audit Event

Audit events support SaaS and team use cases.

```ts
type AuditEvent = {
  id: string
  organizationId?: string
  actorUserId?: string
  action: string
  targetType: string
  targetId: string
  metadata: Record<string, unknown>
  createdAt: Date
}
```
