# Node Stack Deployment

## Purpose

Deploy MetaForge Node Agent and mihomo runtime on edge hosts. One stack per node (or per node group in advanced setups).

## Services

| Service | Image (future) | Notes |
|---------|----------------|-------|
| metaforge-agent | `metaforge/agent:VERSION` | Outbound to API |
| mihomo | pinned mihomo image | Controlled by agent |

**Optional:** `prom/node-exporter` for host metrics.

## Filesystem Layout

```
/opt/metaforge-node/
  docker-compose.yml
  .env

/etc/metaforge-agent/
  agent.yaml

/var/lib/metaforge-agent/
  revisions/
  backups/
  mihomo/config.yaml

/var/log/metaforge-agent/
  agent.log
```

## Environment Variables (Placeholder)

| Variable | Purpose |
|----------|---------|
| `API_URL` | MetaForge API base URL |
| `ENROLLMENT_TOKEN` | One-time token (install only) |
| `NODE_ID` | Set after enrollment (agent writes) |
| `MIHOMO_CONFIG_PATH` | Agent-managed config path |
| `AGENT_CHANNEL` | stable / beta / nightly |

## Networking

- **Default:** bridge network for agent ↔ mihomo communication
- **Host mode:** required when inbound protocols need host port binding (protocol-specific; see R&D)

Firewall:

- **Inbound:** proxy listener ports only (operator-chosen)
- **Outbound:** HTTPS/WSS to API URL
- **No** inbound management API port

## Enrollment

1. Panel: `POST /api/nodes/enrollments` → token (short TTL)
2. Node: start stack with token in env
3. Agent exchanges token for identity
4. Token invalidated; node connects with keypair/session

## Updates

Agent and mihomo updates initiated from panel (see `08-updates.md`). Agent stages, health-checks, rolls back on failure.

## Monitoring

- Heartbeat to API every N seconds
- On-demand log upload
- Optional node-exporter scraped by central Prometheus

## Placeholder Status

`deploy/node/docker-compose.yml` is not yet implemented. See `deploy/node/README.md`.

## Related

- [docs/architecture/03-node-agent.md](../architecture/03-node-agent.md)
- [installation.md](installation.md)
