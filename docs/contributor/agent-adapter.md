# Agent Adapter Guide

Agent adapters translate Biruner jobs into AI CLI execution.

Runner discovers installed AI CLIs. Agent profiles in the control panel choose one discovered CLI and model.

## Adapter Responsibilities

An agent adapter should:

- build command arguments
- prepare instruction files or stdin payloads
- inject allowed environment variables
- run inside the selected workspace
- capture stdout and stderr
- report exit code
- map CLI-specific errors into Biruner failure codes
- avoid source task updates

## Initial Adapters

```text
generic-cli
codex-cli
claude-code
aider
cursor-agent
gemini
```

## Adapter Proposal Checklist

When proposing an adapter, document:

- CLI name
- install command
- auth behavior
- command format
- model selection format
- instruction input method
- non-interactive mode support
- output format
- exit codes
- cancellation behavior
- known limitations
- security concerns

## Example Adapter Notes

```text
CLI: example-agent
Binary: example-agent
Model flag: --model <name>
Instruction: --instruction-file <path>
Workspace: run from repo root
Non-interactive: --yes
Logs: stdout/stderr
Cancel: SIGTERM, then SIGKILL after grace period
```

## Good First Agent Adapter Work

- document Codex CLI command behavior
- document Claude Code non-interactive behavior
- document Aider model selection
- map common CLI failure modes
- define generic CLI adapter payload

