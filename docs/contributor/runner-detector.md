# Runner Detector Guide

Runner detectors find supported AI CLIs installed on a host machine and report inventory to the control plane.

Users should not manually choose which tools a runner exposes. The runner scans the host automatically.

## Detector Responsibilities

A detector should report:

- CLI id
- display name
- binary path
- version
- status
- available models if detectable
- default model if known
- auth or usability status where detectable

## Detection Payload

```ts
type AgentCliInventory = {
  id: string
  name: string
  binary?: string
  version?: string
  status: "available" | "missing" | "unauthenticated" | "error"
  models?: string[]
  modelsUnknown?: boolean
  defaultModel?: string
  error?: string
}
```

## Detection Strategy

Recommended order:

```text
1. check configured override path
2. check PATH
3. check common install locations
4. run safe version command
5. run safe model-list command if supported
6. never run commands that mutate config or start an agent session
```

## Detector Proposal Checklist

For each CLI, document:

- binary names
- common install locations
- version command
- model list command if available
- auth check command if safe
- expected outputs
- failure cases
- platform differences

## Good First Detector Work

- Codex CLI detector notes
- Claude Code detector notes
- Aider detector notes
- Gemini CLI detector notes
- macOS common path behavior
- Linux common path behavior

