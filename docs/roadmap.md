# Roadmap

## v0.1: Local-First Control Plane

Goal: prove the source-to-runner-to-source loop with Notion as the first adapter.

- Docker Compose deployment
- control panel dashboard
- Postgres database
- Notion integration and polling
- configurable Notion field mapping
- task import and status sync
- agent profile CRUD
- repo config CRUD
- runner registration tokens
- runner heartbeat
- host-installed runner command
- installed AI CLI detection
- available model reporting where supported by CLI
- runner job polling
- generic CLI adapter
- stdout/stderr log capture
- job event timeline
- manual retry
- Notion result updates
- dashboard-managed agents, rules, skills, repos, runners, and integrations
- single-admin token auth

## v0.2: Better Agent Runtime

Goal: make agent execution more useful and predictable.

- Codex CLI adapter
- Claude Code adapter
- Aider adapter
- instruction templates
- skill packs
- verification commands
- blocked path checks
- changed file summary
- cancellation support
- live log updates
- Git branch strategy
- optional GitHub PR creation

## v0.3: Safer Distributed Execution

Goal: improve reliability and security for multiple machines.

- clone-per-job workspace mode
- per-job workspace cleanup
- encrypted secrets UI
- runner capability auto-detection
- runner groups
- approval gates
- job lease recovery
- automatic retry for infrastructure failures
- Notion sync backoff and observability

## v0.4: Multi-Source Triggers

Goal: expand beyond Notion without changing the core runtime model.

- GitHub Issues trigger
- Linear trigger
- Jira trigger
- multiple Notion databases
- reusable source adapter interface

## v0.5: SaaS Foundation

Goal: prepare Biruner for hosted control plane and commercial runner offerings.

- organizations and workspaces
- users and roles
- hosted control plane tenancy boundaries
- billing model draft
- runner plans and quotas
- hosted runner pool prototype
- self-hosted runner connection from SaaS control panel
- audit logs per workspace
- usage tracking per job and runner

## Later

- webhooks where source systems support them
- Kubernetes deployment
- managed cloud control panel option
- marketplace-style skills
- paid hosted runners
- bring-your-own-runner SaaS plan
- team auth and roles
- audit export
- usage and cost tracking
- advanced policy engine
