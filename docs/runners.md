# Runners

Runners are host-installed runtime processes that execute jobs assigned by the control panel.

The control plane runs in Docker. The runner should run directly on the host machine so it can use locally installed AI CLIs, language runtimes, package managers, SSH keys, Git credentials, and developer tools without container friction.

## Design Goals

- Install many runners on different machines.
- Run runners directly on the host, not as the default Docker deployment.
- Connect runners outbound to the control panel.
- Let runners automatically detect and advertise every supported AI CLI installed on the host, plus available models, labels, and capabilities.
- Route jobs only to eligible runners.
- Keep execution isolated per job as much as practical.
- Stream events and logs back to the control panel.

## Runner Registration

Flow:

```text
1. User creates a runner in dashboard.
2. Control panel generates a runner token.
3. User installs and starts the host runner with CONTROL_URL and RUNNER_TOKEN.
4. Runner automatically scans the host, then registers metadata, installed CLI list, model list, and capabilities.
5. Dashboard shows runner as online after heartbeat.
```

Example host runner:

```bash
biruner-runner start \
  --control-url https://biruner.example.com \
  --token runner_token \
  --name local-runner \
  --labels local,node,backend \
  --workspace-root /Users/me/workspaces
```

System service installation can be added later:

```bash
biruner-runner service install
biruner-runner service start
```

Docker can remain an optional advanced mode, but it is not the primary runner install path.

## CLI and Model Detection

Runner should scan the host for supported AI agent CLIs and report them to the control panel. Users should not need to manually choose which tools a runner exposes. If the CLI exists on the host and Biruner supports detecting it, the runner should publish it automatically.

Initial CLI targets:

```text
codex
claude
aider
cursor-agent
gemini
custom command
```

Detection should include:

```text
binary path
version
authenticated / usable status where detectable
supported command adapter
available models where CLI exposes them
default model if known
```

Example detection payload:

```json
{
  "agentCLIs": [
    {
      "id": "codex",
      "name": "Codex CLI",
      "binary": "/opt/homebrew/bin/codex",
      "version": "0.42.0",
      "status": "available",
      "models": ["gpt-5-codex", "gpt-5"],
      "defaultModel": "gpt-5-codex"
    },
    {
      "id": "claude-code",
      "name": "Claude Code",
      "binary": "/usr/local/bin/claude",
      "version": "1.2.3",
      "status": "available",
      "models": ["claude-opus-4.1", "claude-sonnet-4"],
      "defaultModel": "claude-sonnet-4"
    }
  ]
}
```

If a CLI cannot expose model inventory reliably, runner should report `modelsUnknown = true` and allow manual model entry in the control panel.

## Heartbeat

Runners should send heartbeat payloads regularly.

Example:

```json
{
  "runnerId": "runner_123",
  "status": "online",
  "labels": ["local", "node", "backend"],
  "capabilities": ["git", "node", "codex-cli", "claude-code"],
  "agentCLIs": ["codex", "claude-code"],
  "activeJobId": "job_123"
}
```

The control panel marks a runner offline if heartbeat is stale.

## Job Claiming

For v0.1, runners should poll for jobs:

```text
POST /api/runners/jobs/next
```

The control panel returns a job only if:

- runner token is valid
- runner is enabled
- runner matches job labels, capabilities, selected CLI, and selected model
- job is queued or lease expired
- global policy allows assignment

## Workspace Modes

### Local Mounted Workspace

The runner receives a repo path under a host workspace root.

Good for solo/local use.

```text
/workspaces/biruner
/workspaces/api-service
```

On macOS this might be:

```text
/Users/me/workspaces/biruner
/Users/me/workspaces/api-service
```

### Clone Per Job

The runner clones the repo into an isolated job directory.

Better for server runners and repeatability.

```text
/workspaces/jobs/job_123/repo
```

This can be added after local mounted workspace mode works.

## Process Management

Runner must handle:

- timeout
- stdout/stderr capture
- process tree cancellation
- exit code reporting
- workspace cleanup policy

## Security Notes

Runners execute commands and agent CLIs. Treat runner machines as trusted execution environments.

Minimum controls:

- runner tokens are hashed in the database
- runner can be disabled from dashboard
- jobs include explicit timeout
- secrets are scoped to agent profile or repo
- logs should redact known secret values
- blocked paths should be checked before final result
- permissions should be explicit per agent profile
- dangerous permissions should require approval before execution
