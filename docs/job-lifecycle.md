# Job Lifecycle

The job lifecycle is the core orchestration flow in Biruner.

## High-Level Flow

```text
Source Ready Task
  -> Internal Task Imported
  -> Job Queued
  -> Runner Leased
  -> Workspace Prepared
  -> Agent Running
  -> Verification Running
  -> Result Reported
  -> Source Updated
```

## Task Status

Internal task statuses:

```text
imported
ready
queued
running
review
done
failed
blocked
cancelled
```

## Job Status

Job statuses:

```text
queued
leased
preparing
running
verifying
succeeded
failed
cancelled
expired
```

## Job Creation

A job is created when:

- source task matches trigger rule
- mapped agent exists
- mapped repo exists
- no active job exists for the task
- task is not blocked by approval policy

## Lease Model

Leases prevent duplicate execution and recover from dead runners.

```text
queued -> leased
leased has runnerId and leaseExpiresAt
runner renews lease during heartbeat
expired lease returns to queued or failed after max attempts
```

## Event Timeline

Each job should record events.

Example event types:

```text
job.created
job.queued
job.leased
runner.heartbeat
workspace.prepared
agent.started
agent.log
agent.exited
verification.started
verification.succeeded
verification.failed
job.succeeded
job.failed
source.updated
```

## Failure Handling

Failure should be explicit and visible.

Failure categories:

```text
source_sync_error
no_eligible_runner
runner_lost
workspace_error
agent_exit_nonzero
timeout
verification_failed
policy_blocked
source_update_failed
```

Biruner should store both a machine-readable failure code and a human-readable summary.

## Retry

Retry behavior:

- manual retry from dashboard in v0.1
- automatic retry only for infrastructure failures later
- never automatically retry policy-blocked jobs
- keep each attempt as separate job or run record

## Cancellation

Cancellation in v0.1 can be best-effort:

```text
control panel marks job cancellation requested
runner polls or sees flag during heartbeat
runner kills process tree
runner reports cancelled
control panel updates source task
```

Full process-tree cancellation varies by OS and runner implementation.
