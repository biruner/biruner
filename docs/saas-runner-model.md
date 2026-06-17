# SaaS and Runner Model

Biruner by Bynify Labs starts as self-hosted software, but the architecture should allow a SaaS control plane and commercial runner offerings later.

## Possible Product Modes

### Self-Hosted

User runs control panel, database, worker, and runners.

```text
user infrastructure owns everything
```

### Hosted Control Plane, Self-Hosted Runners

Biruner hosts the dashboard/API/worker. Users install runners on their own machines.

```text
Biruner Cloud owns control plane
customer owns runner execution
```

This is a strong early SaaS model because code and secrets can stay on customer machines.

### Hosted Control Plane, Hosted Runners

Biruner hosts both control plane and runner capacity.

```text
Biruner Cloud owns control plane and runner pool
```

This can become a paid runner product.

## Runner Commercial Model

Possible offerings:

```text
free self-hosted runners
paid hosted shared runners
paid hosted dedicated runners
GPU or high-memory runners later
team runner pools
private network runners later
```

## Billing Units

Potential billing metrics:

```text
runner minutes
concurrent jobs
hosted runner size
number of connected runners
number of users
artifact/log retention
premium source adapters
```

Avoid billing design in v0.1, but record usage events early so SaaS does not require a data model rewrite.

## SaaS Architecture Concepts

Future SaaS needs:

```text
organization
workspace
user
role
membership
subscription
usage event
runner pool
runner ownership
secret scope
audit log
tenant isolation
```

## Security Direction

Hosted control plane with self-hosted runners is safer to launch before hosted code execution.

Reasons:

- customer code can stay on customer infrastructure
- secrets can stay scoped to customer runner machines
- Biruner Cloud stores orchestration metadata and logs only
- runner outbound connection avoids exposing customer networks

Hosted runners require stronger isolation:

- ephemeral workspaces
- per-job containers or VMs
- strict network policy
- secret injection controls
- artifact cleanup
- abuse prevention
- cost controls
