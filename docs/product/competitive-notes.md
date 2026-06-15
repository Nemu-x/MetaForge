# Competitive Notes

## Inspiration Only

Remnawave, PasarGuard, 3x-ui, and Marzban are **product inspiration only**.

MetaForge must **not** copy:

- Source code
- UI assets, icons, logos, or templates
- Database schemas
- Proprietary design or branding

We study these projects for workflow ideas (subscriptions, node management, operator UX patterns) and deliberately build a distinct mihomo-native platform.

## How MetaForge Differs

| Aspect | Typical Xray-based panels | MetaForge |
|--------|---------------------------|-----------|
| Runtime core | Xray-core | **mihomo** |
| Config model | Often YAML-centric editing | **Typed domain model → renderer** |
| Deployments | Script/SSH patterns common | **Agent transaction + rollback** |
| Subscription | Sometimes bundled with admin | **Separated portal service** |
| Device limits | Varies; often overstated | **Honest soft + per-device creds** |
| Install | Bash installers common | **Docker Compose first** |
| Engineering | Ad hoc features | **OpenSpec-driven** |

## MetaForge Priorities

1. **Safe deployments** — immutable revisions, validation, rollback-first agent
2. **Subscription portal separation** — security and scaling isolation
3. **mihomo honesty** — capabilities validated before claims
4. **Modern operator UX** — original dark-first infrastructure dashboard
5. **No bash control plane** — desired state in API/DB, agents apply

## What We Admire (Conceptually)

- Clean subscription delivery UX
- Node health visibility
- Traffic and user management workflows
- Docker-friendly operations (where applicable)

## What We Reject

- Copy-paste UI or code
- Unverifiable protocol support matrices
- Perfect HWID DRM marketing
- `curl | bash` production installs without signature verification
- SSH/sed as primary deployment architecture

## Positioning Statement

MetaForge is for operators who choose **mihomo** as their proxy runtime and want a **trustworthy control plane** — not a skin on another project's codebase.

## Related

- [vision.md](vision.md)
- [competitive-notes.md](competitive-notes.md) — this document
