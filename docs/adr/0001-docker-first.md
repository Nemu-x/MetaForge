# ADR 0001: Docker-First Deployment

## Status

Accepted

## Context

MetaForge must be installable and operable by proxy infrastructure operators without fragile host-specific shell automation. The team needs reproducible deployments across demo, production, and edge node environments.

Alternatives included bare-metal bash installers (common in legacy panels), Kubernetes-first design, and manual package installation.

## Decision

MetaForge adopts **Docker-first** deployment:

- Every deployable component ships as a Docker image
- Production installation uses **Docker Compose** as the primary orchestrator
- Documented profiles: all-in-one demo, production panel, subscription-only, node, optional metrics
- Kubernetes support is explicitly deferred post-MVP

## Consequences

**Positive:**

- Reproducible environments across hosts
- Clear service boundaries map to containers
- Simplified upgrade path via image pinning
- Operators familiar with Docker can adopt quickly

**Negative:**

- Requires Docker on all hosts (acceptable for target users)
- Host networking nuances for some proxy protocols need documentation
- Compose HA limitations until Kubernetes phase

## Alternatives Considered

| Alternative | Why rejected for MVP |
|-------------|---------------------|
| Bash installer | Fragile, not desired-state aligned with MetaForge principles |
| Kubernetes-first | Higher complexity; premature for MVP |
| Bare binaries only | Harder to orchestrate multi-service panel |

## References

- [docs/deployment/docker.md](../deployment/docker.md)
- [docs/architecture/00-overview.md](../architecture/00-overview.md)
