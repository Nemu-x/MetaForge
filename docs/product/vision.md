# MetaForge Product Vision

## Slogan

**MetaForge — control plane for mihomo-native proxy infrastructure.**

## What MetaForge Is

MetaForge is a mihomo-native infrastructure management platform for operators who need:

- Safe, revisioned deployments to proxy nodes
- Modern admin control plane with audit and rollback
- Separated public subscription portal for end users
- Device-aware subscription delivery with honest HWID limitations
- Docker-first installation and operations
- Spec-driven engineering via OpenSpec

## What MetaForge Is Not

- A bash installer or shell-script control plane
- A Remnawave/PasarGuard/3x-ui/Marzban clone
- A claim of every protocol or perfect device DRM on day one
- An automatic censorship circumvention product

## Primary Components

1. **MetaForge Admin Panel** — private operator UI
2. **MetaForge API** — backend control plane and desired state owner
3. **MetaForge Worker** — async jobs (render, deploy orchestration, aggregation)
4. **MetaForge Scheduler** — periodic tasks (health, quotas, updates)
5. **MetaForge Subscription Portal** — public config delivery and user status
6. **MetaForge Node Agent** — outbound edge controller with rollback
7. **Mihomo Runtime** — proxy core on each node
8. **Optional Gateway** — TLS, routing, ACME

## Core Value Propositions

| Value | Description |
|-------|-------------|
| mihomo-native | Built around mihomo capabilities, honestly documented |
| Safe deployments | Immutable revisions, staged apply, health checks, rollback |
| Modern UX | Dark-first infrastructure dashboard, dense tables, real-time status |
| Security by design | Separated sub portal, RBAC, encrypted secrets, audit logs |
| Docker-first | Compose profiles for demo, production, sub-only, and node |
| Spec-driven | Every feature starts in OpenSpec before code |

## Target Users

- **Operators** — deploy and manage proxy infrastructure for clients
- **End users** — consume subscriptions via portal (no admin access)

## Success Criteria (Long-term)

Operators choose MetaForge because it is the most trustworthy and polished way to run mihomo at scale — not because it copies another panel's look or shortcuts safety.

## Related

- [mvp.md](mvp.md)
- [feature-map.md](feature-map.md)
- [competitive-notes.md](competitive-notes.md)
