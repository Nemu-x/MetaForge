# Production Panel Stack

## Purpose

Full MetaForge control plane for production operators: admin UI, API, worker, scheduler, subscription portal, database, cache, and gateway.

## Services

| Service | Role | Scaling |
|---------|------|---------|
| gateway | TLS, routing | 1 (or external LB) |
| postgres | System of record | 1 (HA future) |
| redis | Queues, cache | 1 (HA future) |
| api | Control plane API | Horizontal |
| worker | Background jobs | Horizontal |
| scheduler | Cron tasks | 1 with leader lock |
| admin | Admin UI | Static replicas |
| sub | Subscription portal | Horizontal |

## Optional Metrics Profile

| Service | Role |
|---------|------|
| prometheus | Metrics collection |
| grafana | Dashboards |
| loki | Log storage |
| promtail | Log shipper |

## Network Layout

```
Internet
    │
    ▼
┌─────────┐
│ Gateway │
└────┬────┘
     ├── admin.example.com → admin
     ├── api.example.com    → api
     └── sub.example.com    → sub

Internal network (not public):
    api ↔ postgres, redis
    worker ↔ postgres, redis
    scheduler ↔ postgres, redis
```

## Persistence

- `postgres_data` — critical; daily backups required
- `metaforge_backups` — encrypted DB dumps pre-migration
- `redis_data` — job durability (AOF recommended)

## Secrets

All from `.env` (see `.env.example`):

- `JWT_SECRET`, `ENCRYPTION_KEY`, `NODE_ENROLLMENT_SECRET`
- `POSTGRES_PASSWORD`, `DATABASE_URL`, `REDIS_URL`
- `METRICS_USER`, `METRICS_PASSWORD` (if metrics enabled)

## Resource Sizing (Starting Point)

| Scale | CPU | RAM | Notes |
|-------|-----|-----|-------|
| Small (<100 users) | 2-4 | 4-8 GB | Combined worker+scheduler |
| Medium | 4-8 | 8-16 GB | Separate worker replicas |

Tune after load testing (P9).

## Security Checklist

- [ ] Admin domain not publicly indexed
- [ ] Subscription domain has no `/api/admin` routes
- [ ] TLS 1.2+ only
- [ ] Firewall: only gateway ports public
- [ ] Postgres/Redis not exposed to internet
- [ ] Audit log retention configured

## Placeholder Compose

Actual `docker-compose.yml` will be added in `monorepo-setup` OpenSpec change. Until then, see `deploy/compose/README.md`.

## Related

- [docker.md](docker.md)
- [subscription-stack.md](subscription-stack.md)
