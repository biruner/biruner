# Deployment

Biruner is designed with Docker for the control plane and host-installed runners for execution. A future SaaS mode can host the control plane and offer self-hosted or hosted runners.

## Control Plane Deployment

Recommended v0.1 services:

```text
control-web
control-worker
postgres
```

Example Docker Compose shape:

```yaml
services:
  control-web:
    image: biruner/control:latest
    ports:
      - "3000:3000"
    env_file: .env
    depends_on:
      - postgres

  control-worker:
    image: biruner/control:latest
    command: biruner-worker
    env_file: .env
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: biruner
      POSTGRES_USER: biruner
      POSTGRES_PASSWORD: biruner
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## Runner Deployment

Runners are deployed separately from the control plane and should run directly on the host by default.

Example host runner:

```bash
biruner-runner start \
  --control-url https://biruner.example.com \
  --token runner_token \
  --name local-runner \
  --labels local,node,backend \
  --workspace-root /Users/me/workspaces
```

The runner should automatically detect installed AI CLIs and report available models to the control plane. Users do not manually choose which AI tools a runner exposes. Docker runner packaging can exist later as optional mode, but it is not the primary install path.

## Environment Variables

Control plane:

```text
DATABASE_URL
APP_URL
ADMIN_TOKEN
ENCRYPTION_KEY
NOTION_TOKEN
```

Runner:

```text
CONTROL_URL
RUNNER_TOKEN
RUNNER_NAME
RUNNER_LABELS
WORKSPACE_ROOT
```

## Hosting Options

Good initial targets:

- local Docker Compose
- single VPS Docker Compose
- private server with runners on developer machines

Later targets:

- Kubernetes
- Nomad
- managed Postgres
- cloud-hosted control panel with self-hosted runners
- cloud-hosted control panel with paid hosted runners

## Security Defaults

Minimum deployment defaults:

- require `ADMIN_TOKEN` for dashboard/API in v0.1
- store runner token hashes, not plaintext tokens
- encrypt integration secrets at rest
- run control plane behind HTTPS in non-local deployments
- keep runner machines trusted and isolated
- avoid exposing runner HTTP servers publicly
