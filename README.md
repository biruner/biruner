# Biruner

Biruner by Bynify Labs

[![Status](https://img.shields.io/badge/status-design%20phase-orange)](#project-status)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](#license)
[![Language](https://img.shields.io/badge/readme-English-blue)](README.md)
[![Bahasa Indonesia](https://img.shields.io/badge/baca-Bahasa%20Indonesia-red)](README.id.md)

Biruner is an open-source control plane by Bynify Labs for running coding agents from external task sources. It starts with Notion, but the architecture is source-agnostic by design.

Use your existing task system for planning. Use Biruner for orchestration: agent profiles, rules, permissions, skills, runners, logs, retries, and status updates.

```text
Task Source
(Notion first, more later)
  -> Biruner Control Plane
  -> Job Queue
  -> Host Runner
  -> Local AI CLI Agent
  -> Git Repo / PR / Artifacts
  -> Biruner Control Plane
  -> Source Status Update
```

## Why Biruner

Most coding-agent platforms expect tasks to live inside their own product. Biruner takes another path:

- Keep tasks in tools teams already use, starting with Notion.
- Manage agents, rules, skills, permissions, integrations, repos, and runners from one dashboard.
- Run host-installed runners that automatically discover available AI CLIs on the machine.
- Let agent profiles choose from discovered CLIs and models.
- Keep runners connected outbound to the control plane.
- Support self-hosted deployments first, with a SaaS and hosted-runner path later.

## Core Ideas

### Control Plane

The dashboard and API. It manages configuration, source integrations, agent profiles, rules, skills, permissions, runner inventory, scheduling, logs, and run history.

### Worker

The background process for source sync, job scheduling, timeouts, lease recovery, and source status updates.

### Host Runner

A host-installed daemon or binary. It connects to the control plane, automatically detects installed AI CLIs, claims jobs, runs the selected agent runtime, streams logs, and reports results.

Runner does not manually choose tools. It scans the host and reports what exists.

### Agent Profile

A reusable execution profile managed in the control panel. It selects a discovered AI CLI and model, then defines instruction, rules, permissions, skills, timeout, repo behavior, and result handling.

### Source Adapter

A connector for external task systems. Notion is first. GitHub Issues, Linear, Jira, and GitLab Issues are planned later.

## Planned Features

- Source-agnostic task ingestion.
- Notion polling and field mapping.
- Dashboard-managed agent profiles.
- Host-installed runner daemon.
- Automatic AI CLI discovery on runners.
- Model inventory reporting when supported by the CLI.
- Rules, permissions, and skill packs.
- Postgres-backed job queue and leases.
- Run timeline, logs, artifacts, retries, and failure reasons.
- Source status/result sync.
- Docker Compose control-plane deployment.
- Future SaaS mode with self-hosted and hosted runners.

## Example Flow

1. Create task in Notion.
2. Set source fields such as `Status = Ready`, `Agent = Codex Backend`, and `Repo = api-service`.
3. Biruner imports the task and creates a job.
4. A host runner that has the required CLI/model claims the job.
5. Runner executes the configured agent profile.
6. Biruner records logs, events, changed files, test results, and artifacts.
7. Biruner updates the source task with run URL, status, PR URL, summary, or error.

## Project Status

Biruner is currently in concept and architecture design. No production runtime has been implemented yet.

Current focus:

- product specification
- architecture docs
- contributor docs
- MVP implementation plan

## MVP Scope

Biruner v0.1 should prove the full loop with Notion as the first source adapter:

- Docker Compose deployment for control plane, worker, and Postgres.
- Host-installed runner daemon or binary.
- Runner registration tokens.
- Runner heartbeat and automatic AI CLI discovery.
- Dashboard for tasks, runs, agents, skills, rules, runners, repos, and integrations.
- Notion polling with configurable field mapping.
- Postgres-backed job queue.
- Generic CLI adapter and at least one first-class AI CLI adapter.
- Run logs and event timeline.
- Source status/result updates for Notion.
- Single-admin or local-first authentication.

Out of scope for v0.1:

- full multi-tenant SaaS
- billing
- hosted runner marketplace
- Kubernetes orchestration
- complex policy DSL
- internal task board replacing external task sources

## Documentation

Product and architecture:

- [Concept](docs/concept.md)
- [Architecture](docs/architecture.md)
- [Control Panel](docs/control-panel.md)
- [Source Adapters](docs/source-adapters.md)
- [Notion Integration](docs/notion-integration.md)
- [Runners](docs/runners.md)
- [Agents, Rules, and Skills](docs/agents-rules-skills.md)
- [Job Lifecycle](docs/job-lifecycle.md)
- [Deployment](docs/deployment.md)
- [Data Model](docs/data-model.md)
- [SaaS and Runner Model](docs/saas-runner-model.md)
- [Roadmap](docs/roadmap.md)

Contributor docs:

- [Contributing Guide](CONTRIBUTING.md)
- [Development Guide](docs/development.md)
- [Project Structure](docs/project-structure.md)
- [Decision Records](docs/decisions.md)
- [Security Policy](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

Translations:

- [English](README.md)
- [Bahasa Indonesia](README.id.md)

## Contributing

Biruner is early. The most useful contributions right now are design feedback, source adapter proposals, runner detection research, security review, and MVP implementation planning.

Start with [CONTRIBUTING.md](CONTRIBUTING.md).

Good first contribution areas:

- document AI CLI detection behavior
- propose source adapters
- write skill pack examples
- improve Notion mapping examples
- review runner security boundaries
- improve Bahasa Indonesia docs
- add architecture decision records

Contributor guides:

- [Source Adapter Guide](docs/contributor/source-adapter.md)
- [Agent Adapter Guide](docs/contributor/agent-adapter.md)
- [Runner Detector Guide](docs/contributor/runner-detector.md)
- [Skill Pack Guide](docs/contributor/skill-pack.md)
- [Community Guide](docs/community.md)

## Security

Biruner runs agent commands on trusted runner machines. Treat runner hosts as sensitive execution environments. See [SECURITY.md](SECURITY.md) for the current security model and reporting process.

## License

Biruner Community Edition is planned to use AGPL-3.0.

Enterprise and hosted cloud features may be offered separately by Bynify Labs under a commercial license. SDKs and protocol libraries may use Apache-2.0 where a more permissive ecosystem license is useful.
