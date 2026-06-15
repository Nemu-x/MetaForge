# MetaForge MVP Definition

## MVP Objective

Enable a single operator to run a minimal but complete mihomo-native control plane: one panel stack, one node, one protocol, one user, one device, one subscription, one deployment with rollback.

## MVP User Journey

| Step | Capability |
|------|------------|
| 1 | Install panel stack with Docker Compose |
| 2 | Create admin account |
| 3 | Enroll one node agent |
| 4 | Verify mihomo runtime health |
| 5 | Create one inbound/listener |
| 6 | Create one client account |
| 7 | Bind one device |
| 8 | Generate mihomo subscription |
| 9 | Deploy config revision to node |
| 10 | Rollback config revision |
| 11 | See node/user status in admin UI |

## MVP Component Scope

| Component | MVP |
|-----------|-----|
| API | Auth, nodes, clients, devices, one inbound, render, deploy, sub token admin |
| Admin UI | Dashboard (basic), nodes, users, deployments, settings (minimal) |
| Subscription Portal | `/sub/:token`, status, mihomo YAML, QR, device activate |
| Worker | Config render jobs, deployment queue |
| Scheduler | Node heartbeat timeout, basic health |
| Node Agent | Enroll, heartbeat, apply revision, rollback, health report |
| Mihomo | One verified inbound protocol |

## Explicitly Out of MVP

- Billing/payments
- Mobile app
- Kubernetes
- Multi-tenant SaaS
- All protocols (only one verified)
- Perfect HWID DRM
- SSH-based provisioning as core path
- sing-box output
- Auto-updates without admin approval
- HA / multi-region

## MVP Protocol Rule

Do not ship a protocol until `research-mihomo-runtime-capabilities` validates:

- Multi-user credential support
- Safe reload path
- Subscription credential mapping

## MVP Acceptance Tests (Future)

1. Fresh Compose up → admin login works
2. Node enrollment → online within 60s
3. Create user → subscription URL returns valid mihomo YAML
4. Deploy revision → agent reports succeeded
5. Induce bad config → automatic or manual rollback restores service
6. Subscription portal has zero admin API routes exposed

## Phase After MVP

See [BACKLOG.md](../../BACKLOG.md) P6–P9: full admin UI, observability, auto-updates, hardening.
