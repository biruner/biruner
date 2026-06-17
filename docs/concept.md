# Concept

Biruner is an orchestration system for developer agents where external task tools remain the task source of truth.

The system watches task sources, turns eligible tasks into internal jobs, routes those jobs to connected runners, executes configured agent runtimes, and writes results back to the originating source.

## Product Statement

```text
Run coding agents from the task tools you already use.
```

Expanded:

```text
Biruner is a control plane that watches external task sources, routes tasks to distributed agent runners, streams execution logs, and writes status, pull request links, and results back to the source system. Notion is the first supported source adapter.
```

## Principles

- External task tools are the task source of truth.
- Notion is the first adapter, not the product boundary.
- Biruner is a control plane, not a replacement project manager.
- Agents, runners, skills, rules, repos, integrations, and execution policy are managed from the dashboard.
- Runners execute work; the control panel coordinates work.
- Runners connect outbound to avoid exposing runner machines.
- Agent configuration should be explicit and auditable.
- Trusted local and self-hosted use cases come first.
- Security boundaries should be visible from the beginning, even if v0.1 is local-first.

## Target User

The first target user is a solo developer who already uses Notion for task planning and wants to delegate selected engineering tasks to CLI coding agents.

The open-source audience expands from there:

- small teams using Notion as their planning tool
- teams using GitHub Issues, Linear, or Jira later
- developers running multiple local or server machines
- users who want bring-your-own agent CLI
- teams that prefer self-hosted automation over hosted agent platforms
- SaaS customers who want hosted control plane with self-hosted or rented runners

## What Biruner Is

- A dashboard and API for configuring agent automation.
- A source-adapter trigger system, starting with Notion.
- A dashboard for managing agents, skills, rules, runners, repos, and integrations.
- A job scheduler for agent runs.
- A distributed runner system.
- A log and run history viewer.
- A policy layer for rules, timeouts, repo scope, and approvals.

## What Biruner Is Not

- Not a full Notion replacement.
- Not a general-purpose CI/CD platform.
- Not a cloud-only SaaS in the beginning.
- Not a billing or runner marketplace platform in v0.1.
- Not a guarantee that agent output is correct without review.

## Example Use Case

1. User creates a task in Notion: `Fix Shopify webhook retry bug`.
2. User sets `Agent = Codex Backend` and `Status = Ready`.
3. Biruner imports the task and creates a job.
4. A runner with labels `backend` and a discovered `codex` CLI claims the job.
5. Runner prepares the repo workspace and runs the configured agent command.
6. Agent modifies code, runs tests, and optionally creates a pull request.
7. Runner streams logs and final result to Biruner.
8. Biruner updates Notion with `Status = Review`, run URL, PR URL, and summary.
