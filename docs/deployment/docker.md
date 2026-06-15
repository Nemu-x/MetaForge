# Docker Deployment Guide

## Principle

MetaForge is **Docker-first**. Every deployable component must have a Docker image and a documented Compose profile. Production installation uses Docker Compose before any other orchestrator.

Kubernetes is future work, not MVP.

## Deployment Profiles

| Profile | Directory | Use case |
|---------|-----------|----------|
| All-in-one demo | `deploy/compose/demo` (future) | Local testing, evaluation |
| Production panel | `deploy/compose/production` (future) | Full control plane |
| Subscription-only | `deploy/compose/subscription` (future) | Scale public sub traffic |
| Node | `deploy/node` | Edge agent + mihomo |
| Metrics (optional) | `deploy/compose/metrics` (future) | Prometheus/Grafana/Loki |

> **Note:** Compose files in this repository are **placeholders** until application images exist. Do not expect `docker compose up` to run a working stack yet.

## All-in-One Demo Stack

**Services:**

- gateway (Caddy/Traefik/Nginx)
- postgres
- redis
- api
- worker
- scheduler
- admin
- sub

**Purpose:** Single-machine local testing and small installs.

## Production Panel Stack

Same as demo plus:

- TLS via gateway with ACME
- Persistent volumes for Postgres and backups
- Optional metrics profile (Prometheus, Grafana, Loki)

**Expected paths:**

- Compose files: `/opt/metaforge/`
- Persistent data: `/var/lib/metaforge/`

## Subscription-Only Stack

**Services:**

- sub
- redis (optional, for cache/rate limits)
- gateway (optional)

**Connection model:** Prefer read-only API integration over direct DB access from subscription service. Final design in implementation OpenSpec.

## Node Stack

**Services:**

- metaforge-agent
- mihomo

**Optional:** node-exporter

**Networking:** Host networking mode where protocols require direct port binding (document per protocol in R&D).

**Expected paths:**

- Compose files: `/opt/metaforge-node/`
- Agent data: `/var/lib/metaforge-agent/`

## Image Naming (Placeholder)

| Service | Image (future) |
|---------|----------------|
| API | `metaforge/api:VERSION` |
| Admin | `metaforge/admin:VERSION` |
| Sub | `metaforge/sub:VERSION` |
| Worker | `metaforge/worker:VERSION` |
| Scheduler | `metaforge/scheduler:VERSION` |
| Agent | `metaforge/agent:VERSION` |
| Mihomo | `metaforge/mihomo:VERSION` or upstream pin |

## Environment Configuration

See `deploy/compose/.env.example` for required variables.

Never commit real secrets. Generate on install:

- `JWT_SECRET`
- `ENCRYPTION_KEY`
- `NODE_ENROLLMENT_SECRET`
- `POSTGRES_PASSWORD`

## Gateway Routing (Example)

| Host | Backend |
|------|---------|
| `admin.example.com` | admin:3000 |
| `api.example.com` | api:4000 |
| `sub.example.com` | sub:3001 |

Admin and API must not be routed on the subscription domain.

## Volumes

| Volume | Mount | Purpose |
|--------|-------|---------|
| postgres_data | `/var/lib/postgresql/data` | Database |
| metaforge_backups | `/var/lib/metaforge/backups` | DB backups |
| redis_data | `/data` | Queue persistence |

## Health Checks

Each service defines Docker healthcheck:

- API: `GET /health`
- Worker: Redis heartbeat key
- Agent: process + mihomo probe (node stack)

## Related

- [installation.md](installation.md)
- [panel-stack.md](panel-stack.md)
- [node-stack.md](node-stack.md)
- [subscription-stack.md](subscription-stack.md)
- [deploy/compose/README.md](../../deploy/compose/README.md)
