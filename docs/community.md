# Community Guide

Biruner by Bynify Labs should be community-useful before it becomes commercially useful. The Community Edition should remain a real, usable self-hosted product, not a demo shell for paid features.

## Community Goals

- Make the self-hosted loop useful for solo developers and small teams.
- Make adapter and skill contributions easy.
- Keep architecture decisions public.
- Keep security boundaries explicit.
- Support English-first docs with Bahasa Indonesia onboarding.

## What Contributions Help Most

Early high-value contributions:

- source adapter designs
- AI CLI detection notes
- agent adapter behavior docs
- skill pack examples
- runner security review
- Notion template examples
- docs and translations
- state machine and data model review

## Good First Issues

Good first issues should be small, concrete, and low-risk.

Examples:

```text
docs: document Codex CLI detection behavior
docs: add example Notion field mapping
docs: add Laravel skill pack draft
arch: propose GitHub Issues source adapter mapping
security: review runner token handling requirements
```

## Community vs Enterprise

Biruner Community Edition should include enough functionality to be genuinely useful:

```text
self-hosted control plane
host runner
Notion adapter
source adapter framework
basic agent adapters
basic rules, permissions, and skills
logs and run history
Docker Compose control plane deployment
```

Commercial features can focus on hosted operations and team scale:

```text
Biruner Cloud
hosted runners
billing
advanced RBAC
SSO/SAML
advanced audit/compliance
managed support
```

Bynify Labs can build and sell Enterprise, Cloud, hosted runner, and support offerings while keeping Community Edition useful and open.

## Discussion Style

- Prefer concrete examples over broad opinions.
- Describe tradeoffs directly.
- Keep security concerns visible.
- Link relevant docs when proposing changes.
- Use architecture decision records for major decisions.
