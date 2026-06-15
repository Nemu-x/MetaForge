# MetaForge Node Deployment

> **Status: PLACEHOLDER** — Node agent and mihomo images are not yet built.

## Purpose

Deploy MetaForge Node Agent and mihomo on edge hosts using Docker Compose.

## Intended Layout

```
deploy/node/
  README.md           # This file
  .env.example        # Future
  docker-compose.yml  # Future placeholder
```

## Install Flow (Future)

1. Create node enrollment in admin panel.
2. Copy this directory to `/opt/metaforge-node/`.
3. Configure `.env` with `API_URL` and `ENROLLMENT_TOKEN`.
4. Run `docker compose up -d`.
5. Verify node online in admin UI.

## Filesystem on Host

| Path | Purpose |
|------|---------|
| `/opt/metaforge-node/` | Compose project |
| `/etc/metaforge-agent/agent.yaml` | Agent configuration |
| `/var/lib/metaforge-agent/` | Revisions, backups, state |
| `/var/log/metaforge-agent/` | Agent logs |

## Networking Notes

- Agent connects **outbound** to `API_URL` only.
- Proxy listener ports must be opened per inbound configuration.
- Consider `network_mode: host` when protocol requires it (document per R&D).

## Example Compose Snippet (Placeholder — DO NOT USE IN PRODUCTION)

```yaml
# PLACEHOLDER ONLY — images do not exist yet
services:
  metaforge-agent:
    image: metaforge/agent:placeholder
    profiles: ["donotstart"]
    environment:
      API_URL: ${API_URL}
      ENROLLMENT_TOKEN: ${ENROLLMENT_TOKEN}
    volumes:
      - agent-data:/var/lib/metaforge-agent
    restart: unless-stopped

  mihomo:
    image: metaforge/mihomo:placeholder
    profiles: ["donotstart"]
    network_mode: host  # May be required — verify per protocol
    restart: unless-stopped

volumes:
  agent-data:
```

## Documentation

- [docs/deployment/node-stack.md](../../docs/deployment/node-stack.md)
- [docs/architecture/03-node-agent.md](../../docs/architecture/03-node-agent.md)
