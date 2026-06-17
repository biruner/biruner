# Source Adapter Guide

Source adapters connect Biruner to external task systems. Notion is first, but Biruner should support GitHub Issues, Linear, Jira, GitLab Issues, and other tools later.

## Adapter Responsibilities

A source adapter should:

- read changed tasks from the external source
- normalize source-specific fields into Biruner task fields
- validate configuration
- update source status/result fields
- preserve raw source payload for debugging
- avoid scheduling or runner decisions

## Adapter Interface Draft

```ts
interface SourceAdapter {
  listChangedTasks(cursor?: string): Promise<SourceTaskPage>
  getTask(externalId: string): Promise<SourceTask>
  updateTask(externalId: string, update: SourceTaskUpdate): Promise<void>
  validateConfig(config: unknown): Promise<ValidationResult>
}
```

## Normalized Task

```ts
type SourceTask = {
  source: "notion" | "github_issues" | "linear" | "jira" | "gitlab_issues"
  externalId: string
  title: string
  body?: string
  status?: string
  agentKey?: string
  repoKey?: string
  priority?: string
  labels?: string[]
  url?: string
  raw: unknown
}
```

## Proposal Checklist

When proposing a source adapter, document:

- source system name
- auth method
- polling or webhook support
- task fields available
- field mapping strategy
- status update strategy
- rate limits
- idempotency risks
- API permissions required
- security risks

## Good First Source Adapter Work

- document GitHub Issues field mapping
- document Linear task mapping
- document Jira status mapping
- add Notion database template examples
- define retry behavior for source update failure

