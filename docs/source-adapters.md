# Source Adapters

Source adapters connect Biruner to external task systems. Notion is the first adapter, but the core model should support more sources later.

## Goals

- Keep source-specific logic outside the scheduler.
- Normalize external tasks into a common internal task shape.
- Write status, links, and summaries back to the source.
- Let users configure field mapping per source.
- Support polling first, webhooks later where available.

## Initial Source Adapter Interface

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
  source: "notion" | "github_issues" | "linear" | "jira"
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

## Trigger Contract

Each source adapter produces normalized fields. Biruner evaluates trigger rules against those fields.

Example:

```json
{
  "status": "Ready",
  "agentKeyPresent": true,
  "repoKeyPresent": true
}
```

## Source Update Contract

Biruner should write a small result payload back to the source:

```text
status
run URL
PR URL
summary
error message
last updated time
```

Large logs and artifacts stay in Biruner.

## Planned Adapters

Recommended order:

```text
1. Notion
2. GitHub Issues
3. Linear
4. Jira
5. GitLab Issues
```

Notion should prove the mapping system. GitHub Issues should prove webhook support. Linear and Jira should prove team workflow support.

