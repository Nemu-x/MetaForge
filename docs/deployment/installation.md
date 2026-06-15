# Installation Guide

## Overview

MetaForge installation is Docker Compose-based. This document describes the **intended** installation UX. Executable installers are **not yet implemented** — this is planning documentation only.

## Prerequisites

- Linux host (Ubuntu 22.04+ or similar) with Docker Engine and Docker Compose v2
- Domain names for admin, API, and subscription (production)
- TLS termination via gateway container or external load balancer
- Minimum resources (demo): 2 CPU, 4 GB RAM, 20 GB disk

## Panel Installation (Intended Flow)

1. Operator obtains MetaForge release bundle (Compose files + `.env.example`).
2. Operator copies to `/opt/metaforge/`.
3. Operator generates secrets and fills `.env` from `.env.example`.
4. Operator runs documented `docker compose up -d` (future verified command).
5. First-start wizard or CLI creates initial admin user.
6. Operator configures gateway domains and TLS.
7. Operator verifies API health and admin UI login.

**Not acceptable for production:**

- Unverified `curl | bash` without checksum/signature verification
- Manual secret generation in documentation commits

**Future one-line installer requirements:**

- Pinned versions
- Checksum/signature verification
- Non-root option where possible
- Idempotent re-run support

## Node Installation (Intended Flow)

1. Admin creates node in panel → receives one-time enrollment token.
2. Operator copies node Compose bundle to `/opt/metaforge-node/`.
3. Operator sets `ENROLLMENT_TOKEN` and `API_URL` in `.env`.
4. Operator runs `docker compose up -d` for agent + mihomo.
5. Agent enrolls outbound to API.
6. Node appears online in admin UI.

No inbound management port required on node firewall.

## Post-Install Checklist

- [ ] Admin login works
- [ ] API `/health` returns OK
- [ ] Subscription domain serves only public routes
- [ ] Node enrolled and heartbeat active
- [ ] Backup volume configured
- [ ] Metrics endpoint protected (if enabled)

## Upgrade (Future)

See [docker.md](docker.md) and `docs/architecture/08-updates.md`. Updates require admin approval, signed manifest, backup before migrations.

## Uninstall

Stop Compose stacks, archive `/var/lib/metaforge` and `/var/lib/metaforge-agent` if data retention required, remove Compose directories.

## SSH Bootstrap (Non-MVP)

SSH may be used later to **bootstrap** Docker and agent install only — not as the core config deployment mechanism.

## Related

- [deploy/compose/README.md](../../deploy/compose/README.md)
- [deploy/node/README.md](../../deploy/node/README.md)
