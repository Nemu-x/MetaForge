# MetaForge Compose Deployment

> **Status: PLACEHOLDER** — Application images and working Compose files do not exist yet. Do not run this expecting a functional stack.

## Purpose

This directory will contain Docker Compose profiles for MetaForge control plane deployments.

## Planned Profiles

| File / Directory | Profile |
|------------------|---------|
| `demo/` | All-in-one local demo |
| `production/` | Production panel stack |
| `subscription/` | Subscription-only |
| `metrics/` | Optional Prometheus/Grafana/Loki |

## Quick Start (Future)

```bash
# NOT YET FUNCTIONAL — illustrative only
cp .env.example .env
# Edit .env with generated secrets
docker compose -f production/docker-compose.yml up -d
```

## Configuration

Copy `.env.example` to `.env` and set all required values. Generate secrets with a cryptographically secure random generator:

```bash
# Example secret generation (run locally, do not commit output)
openssl rand -base64 32
```

## Images

Images will be published as `metaforge/<service>:<version>` after CI/CD is established. Until then, Compose files will use `image: metaforge/api:placeholder` with `profiles: ["donotstart"]` or comments indicating placeholders.

## Documentation

- [docs/deployment/docker.md](../../docs/deployment/docker.md)
- [docs/deployment/installation.md](../../docs/deployment/installation.md)
- [docs/deployment/panel-stack.md](../../docs/deployment/panel-stack.md)

## Support

Issues and feature requests via project tracker (TBD).
