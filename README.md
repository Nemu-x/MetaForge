# MetaForge

**Control plane for mihomo-native proxy infrastructure.**

MetaForge is a spec-driven management platform for proxy nodes, users, devices, subscriptions, config revisions, deployments, traffic limits, and safe updates — built around [mihomo](https://github.com/MetaCubeX/mihomo) as the runtime core.

## What MetaForge Is

- A modern control panel with explicit desired state
- A separated public subscription portal
- A lightweight node agent with rollback-first deployments
- Docker-first installation and operations
- Spec-driven engineering

## What MetaForge Is Not

- A bash installer or shell-script control plane
- A claim of perfect HWID DRM or every protocol on day one

## Repository Layout

```
apps/          # Future: api, admin, sub, worker, scheduler, agent
packages/      # Future: shared types, config-model, api-client, ui
deploy/        # Docker Compose profiles and examples
docs/          # Product, security, deployment, ADRs
```

## Getting Started (Documentation Phase)

This repository is currently in **planning and specification** phase. Runtime product code is not yet implemented.

Public documentation:

1. [`docs/product/vision.md`](docs/product/vision.md) — product vision and positioning
2. [`docs/product/mvp.md`](docs/product/mvp.md) — MVP scope
3. [`docs/deployment/docker.md`](docs/deployment/docker.md) — Docker deployment model
4. [`docs/adr/`](docs/adr/) — architectural decision records

## Development Workflow

Every feature follows a spec-driven change workflow:

**proposal → requirements/specs → design → tasks → implementation → tests → archive**

## License

TBD — to be decided before public release.
