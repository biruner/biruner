# Notion Integration

Notion is the first task source adapter for Biruner. The Notion database remains the place where early users write, organize, assign, and review tasks, while Biruner manages agent configuration, runner execution, logs, and policy.

This integration should be implemented through the generic source adapter model described in [Source Adapters](source-adapters.md).

## Integration Model

Biruner connects to Notion using a Notion integration token and one or more database IDs.

For v0.1, polling is preferred over webhooks because it is easier to deploy and debug.

```text
control-worker -> Notion API -> import changes -> create/update internal tasks
```

## Suggested Notion Database Fields

```text
Name                title
Status              select
Agent               select
Repo                select
Priority            select
Labels              multi_select
Branch              text
Run URL             url
PR URL              url
Last Agent Update   rich_text
Error               rich_text
```

The exact field names should be configurable through field mapping.

## Field Mapping

Example mapping:

```json
{
  "title": "Name",
  "status": "Status",
  "agent": "Agent",
  "repo": "Repo",
  "priority": "Priority",
  "labels": "Labels",
  "branch": "Branch",
  "runUrl": "Run URL",
  "prUrl": "PR URL",
  "lastUpdate": "Last Agent Update",
  "error": "Error"
}
```

## Trigger Rule

The default trigger rule:

```text
Status = Ready
Agent is not empty
Repo is not empty
```

When a page matches the trigger rule, Biruner creates a task if one does not already exist, then creates a job if no active job exists for that task.

## Status Mapping

Recommended Notion statuses:

```text
Backlog
Ready
Queued
Running
Review
Done
Failed
Blocked
```

Internal to Notion mapping:

```text
task imported      -> no change
job queued         -> Queued
job running        -> Running
job succeeded      -> Review or Done
job failed         -> Failed
needs approval     -> Blocked
```

Whether a successful job becomes `Review` or `Done` should be configurable per agent profile.

## Idempotency

Notion pages must not create duplicate jobs.

Rules:

- each Notion page maps to one internal task by `externalId`
- each task can have only one active job at a time
- repeated polling updates task fields but does not duplicate active jobs
- completed jobs can be retried manually or by changing a configured retry field

## Rate Limits and Backoff

The Notion sync worker should:

- store the last successful sync time
- use pagination
- use exponential backoff after API errors
- avoid writing unchanged values back to Notion
- batch updates where possible

## Result Updates

On completion, Biruner should write:

```text
Status
Run URL
PR URL if available
Last Agent Update summary
Error if failed
```

Large logs should stay in Biruner, with Notion receiving only a concise summary and a run link.
