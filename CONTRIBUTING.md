# Contributing to Biruner

Thanks for your interest in Biruner. The project is still in design phase, so the best contributions right now are precise, practical, and architecture-aware.

## Current Contribution Priorities

- Review the product concept and architecture.
- Propose source adapter contracts.
- Research AI CLI detection for host runners.
- Design safe runner permissions and policy boundaries.
- Improve docs and diagrams.
- Help define the MVP implementation plan.

## Before Contributing Code

Biruner does not yet have an implementation stack committed in the repository. Before opening large code changes, open an issue or discussion proposal that covers:

- problem being solved
- proposed architecture
- affected docs
- security impact
- tradeoffs
- MVP compatibility

Large unplanned implementation PRs may be hard to review while the architecture is still moving.

## Documentation Contributions

Docs are welcome now.

Good doc contributions:

- clarify concepts
- add examples
- define edge cases
- improve contributor onboarding
- document source adapter behavior
- document runner detection behavior
- add decision records

Keep docs concrete. Prefer examples, contracts, and lifecycle states over vague product language.

## Contribution Paths

Biruner is designed to grow through adapters, detectors, and skills. Start with these guides:

- [Source Adapter Guide](docs/contributor/source-adapter.md)
- [Agent Adapter Guide](docs/contributor/agent-adapter.md)
- [Runner Detector Guide](docs/contributor/runner-detector.md)
- [Skill Pack Guide](docs/contributor/skill-pack.md)
- [Community Guide](docs/community.md)

Good first contribution types:

- document behavior of an AI CLI
- add an example source mapping
- propose a source adapter contract detail
- draft a skill pack
- improve security notes
- improve diagrams or lifecycle docs
- translate onboarding docs

## Decision Records

Use [docs/decisions.md](docs/decisions.md) for important architecture decisions.

Decision records should include:

```text
Context
Decision
Consequences
Alternatives considered
Status
```

## Commit Style

No strict commit convention is required yet. Recommended prefixes:

```text
docs: update runner discovery model
arch: add source adapter contract
security: document runner permission boundary
feat: add runner heartbeat endpoint
fix: correct job lifecycle state
```

## Pull Request Checklist

Before opening a PR:

- Read the relevant docs.
- Keep scope focused.
- Update docs when behavior or architecture changes.
- Add tests when code exists and behavior is testable.
- Call out security implications.
- Call out breaking changes.

## Security-Sensitive Changes

Changes touching runner execution, secrets, permissions, shell commands, source tokens, or hosted runners require extra review.

Do not publish exploit details in public issues. See [SECURITY.md](SECURITY.md).

## Language

English is the default documentation language. Bahasa Indonesia docs are welcome, especially for README-level onboarding and project notes.
