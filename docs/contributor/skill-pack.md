# Skill Pack Guide

Skill packs are reusable instruction bundles that can be attached to agent profiles.

Skills should encode practical development guidance, required capabilities, and verification commands. They should not hide security policy.

## Skill Structure

```yaml
name: Laravel
description: Laravel backend development conventions.
requiredCapabilities:
  - php
  - composer
instruction: |
  Follow Laravel conventions.
  Prefer feature tests for HTTP behavior.
  Run targeted tests for touched code.
verificationCommands:
  - php artisan test
```

## Skill Responsibilities

A skill can define:

- instruction text
- expected repo conventions
- required runner capabilities
- suggested verification commands
- common file paths
- review checklist

A skill should not define:

- secrets
- unrestricted shell access
- hidden permissions
- source-specific task mapping

## Proposal Checklist

When proposing a skill, document:

- target framework or workflow
- required tools
- instruction text
- verification commands
- risky commands to avoid
- example tasks where the skill helps

## Good First Skill Packs

- Laravel
- Next.js
- React UI
- Go backend
- PostgreSQL migration
- Odoo module development
- Docker Compose service
- Test writer
- Bugfix

