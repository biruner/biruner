# Decision Records

This file tracks important architecture decisions.

## ADR-0001: External Task Sources Stay Source of Truth

Status: accepted

### Context

Biruner could build its own task board, but many target users already plan work in Notion or similar tools.

### Decision

Biruner will not replace the task source in v0.1. It will ingest tasks from external sources and write status/results back.

### Consequences

- Source adapters are core architecture.
- Dashboard focuses on orchestration, not project management.
- Notion is first adapter, not the product boundary.

### Alternatives Considered

- Build internal task board first.
- Only support Notion permanently.

## ADR-0002: Runner Is Host-Installed by Default

Status: accepted

### Context

Agent CLIs, repo credentials, language runtimes, and developer tools often already exist on the user's machine.

### Decision

Runner should be installed directly on the host by default. Docker is used for the control plane. Docker runner mode can be optional later.

### Consequences

- Runner can access installed AI CLIs naturally.
- Runner must be treated as trusted command execution.
- Security docs must clearly define host risk.

### Alternatives Considered

- Docker-only runner.
- Remote hosted runners only.

## ADR-0003: Runner Auto-Discovers AI CLIs

Status: accepted

### Context

Users should not manually configure which AI tools a runner exposes.

### Decision

Runner automatically scans the host for supported AI CLIs and reports inventory to the control plane.

### Consequences

- Agent profiles can select from discovered CLIs and models.
- Runner implementation needs detection modules per CLI.
- Unknown model inventory must support manual model entry in the control panel.

### Alternatives Considered

- Manual runner tool configuration.
- One runner per AI CLI.

