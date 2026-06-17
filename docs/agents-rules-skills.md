# Agents, Rules, and Skills

Biruner separates agent execution into profiles, rules, and skills.

## Agent Profile

An agent profile defines how a task is executed. Profiles are created and managed in the control panel.

The runner does not manually choose tools. It automatically reports every supported AI CLI installed on the host. The agent profile then selects which discovered CLI and model it wants to use.

Example:

```yaml
name: Codex Backend
cli: codex
model: gpt-5-codex
adapter: codex-cli
instruction: |
  You are a senior backend developer.
  Follow the existing repository style.
  Make focused changes and run relevant tests.
permissions:
  filesystem: workspace-write
  network: restricted
  shell: allowlisted
timeoutSeconds: 3600
runnerSelector:
  labels:
    - backend
  capabilities:
    - git
    - codex-cli
rules:
  requireCleanWorktree: true
  blockedPaths:
    - .env
    - secrets/
  verificationCommands:
    - npm test
result:
  successStatus: Review
```

## Adapter

An adapter translates a Biruner job into an executable agent runtime.

Initial adapters:

```text
generic-cli
codex-cli
claude-code
aider
custom-docker
```

For v0.1, `generic-cli` can exist as fallback, but the control panel should model first-class AI CLI selection. The runner automatically reports installed CLIs and available models. The agent profile chooses one of those discovered CLIs and a model.

## CLI and Model Selection

The control panel should show CLIs and models discovered from connected runners.

Example:

```text
Runner: ahmad-macbook
Available CLIs:
  Codex CLI
    models: gpt-5-codex, gpt-5
  Claude Code
    models: claude-sonnet-4, claude-opus-4.1
  Aider
    models: manual entry required
```

Agent creation flow:

```text
1. View AI CLIs discovered from connected runners.
2. Choose available AI CLI.
3. Choose detected model or enter model manually.
4. Add instruction.
5. Attach rules, permissions, and skills.
6. Save agent profile.
```

If multiple runners match an agent profile, the selected CLI and model must be available on the runner that claims the job.

## Generic CLI Contract

The runner prepares:

```text
BIRUNER_TASK_ID
BIRUNER_JOB_ID
BIRUNER_RUN_ID
BIRUNER_INSTRUCTION_FILE
BIRUNER_WORKSPACE
```

Then executes the configured command in the workspace.

The adapter records stdout, stderr, exit code, and optional artifact paths.

## Rules

Rules are policy checks applied before, during, and after a run.

Start with structured config, not a custom DSL.

Rule categories:

```text
pre-run     repo exists, clean worktree, branch strategy
runtime     timeout, command adapter, runner eligibility
post-run    tests, blocked paths, changed file summary
approval    require manual approval for sensitive changes
```

Example:

```json
{
  "timeoutSeconds": 3600,
  "maxAttempts": 1,
  "requireCleanWorktree": true,
  "blockedPaths": [".env", "secrets/"],
  "verificationCommands": ["npm test"],
  "requireApprovalForLabels": ["auth", "payment", "migration"]
}
```

## Permissions

Permissions describe what an agent profile is allowed to do during execution.

Start with explicit structured permissions:

```yaml
permissions:
  filesystem: workspace-write
  network: restricted
  shell: allowlisted
  git:
    commit: true
    push: false
    createPullRequest: false
  secrets:
    scopes:
      - github-readonly
  commands:
    allow:
      - npm test
      - npm run build
      - git status
    requireApproval:
      - git push
      - npm publish
```

Permission levels can be refined later, but v0.1 should make permission intent visible in the dashboard before jobs run.

## Skills

A skill is a reusable instruction pack with optional requirements.

Example skill:

```yaml
name: Laravel
description: Laravel backend development conventions.
requiredCapabilities:
  - php
  - composer
instruction: |
  Follow Laravel conventions.
  Prefer feature tests for HTTP behavior.
  Run php artisan test for touched areas.
verificationCommands:
  - php artisan test
```

Skills can be attached to an agent profile. At runtime, Biruner composes task instruction, agent instruction, and skill instructions into one execution prompt or instruction file.

## Instruction Composition

Recommended order:

```text
1. System-level safety and behavior rules
2. Agent profile instruction
3. Attached skill instructions
4. Task title and body from the source adapter
5. Repo and verification instructions
6. Output/reporting requirements
```

This keeps common behavior reusable while preserving task-specific context from the external task source.
