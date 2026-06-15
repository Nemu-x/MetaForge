# ADR 0003: Immutable Config Revisions

## Status

Accepted

## Context

Proxy configuration errors can take production nodes offline. Legacy workflows often mutate live YAML with scripts, making rollback and audit difficult.

MetaForge must generate mihomo configuration from typed domain models and deploy safely with rollback.

## Decision

Every generated mihomo config is stored as an **immutable ConfigRevision**:

- Contains `rendered_yaml`, `checksum`, `model_snapshot_json`, lifecycle status
- Deployments reference a specific revision ID
- Agent applies revisions through a staged transaction with snapshot and health checks
- Failed apply triggers rollback to previous known-good revision
- No string-patch editing (`sed`, regex) as the core deployment mechanism

## Consequences

**Positive:**

- Full audit trail of what was deployed when
- Deterministic rollback to any prior revision
- Enables diff UI and reproducible renders
- Separates validation from apply

**Negative:**

- Storage growth from retained YAML (mitigate with retention policy)
- Renderer must be deterministic and well-tested
- More moving parts than "edit file and reload"

## Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| Live YAML editor as source of truth | No typed validation; drift from domain model |
| Git on node as revision store | Node not authoritative; inconsistent across fleet |
| SSH sed patches | Unsafe; no structured rollback |

## References

- [docs/architecture/05-mihomo-config.md](../architecture/05-mihomo-config.md)
- [docs/architecture/07-deployments.md](../architecture/07-deployments.md)
