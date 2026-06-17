# Security Policy

Biruner orchestrates agent execution. Security matters from the first design phase because runners execute commands on real machines.

## Current Status

Biruner is not production-ready. No production runtime exists yet.

## Security Model

Initial assumptions:

- Control plane can run in Docker.
- Runners are installed directly on trusted host machines.
- Runners connect outbound to the control plane.
- Runner hosts may access source code, local credentials, AI CLIs, package managers, and development tools.
- Agent execution must be treated as sensitive command execution.

## Sensitive Areas

- runner registration tokens
- source integration tokens
- AI provider credentials
- repo credentials and SSH keys
- shell command execution
- file system permissions
- network permissions
- hosted runner isolation
- logs and artifacts
- source status updates

## Reporting Vulnerabilities

Do not disclose vulnerabilities publicly before maintainers have had time to review them.

Until a dedicated security email exists, report privately to the project maintainer through the most appropriate private channel available. Include:

- affected component
- impact
- reproduction steps
- suggested fix if known
- whether the issue is already public

## Security Design Requirements

Security-sensitive implementation should follow these requirements:

- hash runner tokens at rest
- encrypt integration secrets at rest
- scope secrets to agent, repo, runner, or organization
- redact known secrets from logs
- require explicit permissions per agent profile
- require timeouts for every job
- use job leases to avoid duplicate execution
- keep runner inbound ports closed by default
- audit changes to agents, rules, permissions, runners, and secrets

## Hosted Runner Warning

Hosted runners are a future feature and require stronger isolation than self-hosted trusted runners.

Before hosted runners ship, Biruner needs:

- ephemeral workspaces
- process/container/VM isolation
- network egress controls
- secret injection controls
- abuse prevention
- artifact cleanup
- cost controls

