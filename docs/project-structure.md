# Project Structure

This is the proposed repository structure once implementation begins.

```text
biruner/
  apps/
    web/                 control panel dashboard and API
    worker/              source sync, scheduler, timeouts
    runner/              host-installed runner if TypeScript
  packages/
    core/                shared domain types and state machine
    db/                  schema, migrations, query helpers
    source-adapters/     Notion, GitHub Issues, Linear, Jira
    runner-protocol/     API contracts between control and runner
    agent-adapters/      Codex, Claude Code, Aider, generic CLI
    policy/              rules and permissions
    ui/                  shared UI components if needed
  docs/
  scripts/
  docker-compose.yml
  README.md
  README.id.md
```

If the runner is written in Go, use:

```text
cmd/biruner-runner/
internal/runner/
internal/clidetect/
internal/executor/
```

## Boundaries

### Source Adapters

Source adapters only know how to read and update external task systems. They should not decide runner assignment or execute agents.

### Scheduler

Scheduler owns job creation, leases, retries, and runner matching. It should consume normalized tasks, not Notion-specific objects.

### Runner Protocol

Runner protocol should be stable and versioned. Runners may be upgraded independently from the control plane later.

### Agent Adapters

Agent adapters translate job payload into CLI execution. They should not own task source updates.

### Policy

Policy should be explicit structured config. Avoid hiding important safety behavior only inside prompts.

