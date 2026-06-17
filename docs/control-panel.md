# Control Panel

The control panel is the main product surface for Biruner. External task sources hold task planning data, but Biruner owns agent orchestration configuration and execution visibility.

## Responsibilities

The dashboard should manage:

- task source integrations
- source field mappings
- repos and workspace strategy
- agent profiles
- rules and approval gates
- skills and instruction packs
- runners and runner groups
- secrets and environment variables
- jobs, runs, logs, artifacts, and retries
- organization settings when SaaS support exists

## Dashboard Sections

Recommended first navigation:

```text
Overview
Tasks
Runs
Agents
Skills
Rules
Runners
Repos
Integrations
Settings
```

## Agents

Agent management should live in the control panel, not in Notion.

Agent profile fields:

```text
name
description
AI CLI
model
adapter
instruction
attached skills
rules
permissions
runner selector
timeout
verification commands
result behavior
secrets scope
```

Notion or other sources should reference an agent by a mapped field value. The actual agent configuration stays in Biruner.

## Rules

Rules should also be controlled from the dashboard.

Examples:

```text
require clean worktree
create branch per job
block path patterns
require approval for labels
limit runtime
require verification command
require pull request before success
```

## Skills

Skills are reusable instruction packs and optional requirements. They should be managed centrally so multiple agents can reuse them.

Example skills:

```text
Laravel
React Frontend
Postgres Migration
Bugfix
Refactor
Test Writer
```

## Runners

Runner management should include:

```text
create runner token
disable runner
view heartbeat
view labels and capabilities
view installed AI CLIs
view available models per CLI
view active job
assign runner group
set concurrency limit
view recent jobs
```

## SaaS Readiness

Even when v0.1 is self-hosted, the control panel should avoid assumptions that block SaaS later.

Design with these concepts in mind:

```text
workspace / organization
user
role
runner ownership
integration ownership
secret scope
usage tracking
audit log
```

These do not all need implementation in v0.1, but table names, API boundaries, and config ownership should not assume only one global user forever.
