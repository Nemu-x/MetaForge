# MetaForge Feature Map

## Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | MVP target |
| 🔶 | Post-MVP planned |
| 🔬 | Blocked on R&D |
| ❌ | Non-goal |

## Control Plane

| Feature | Phase | Notes |
|---------|-------|-------|
| Admin auth (email/password) | ✅ P1 | |
| RBAC | ✅ P1 | Basic roles |
| API tokens | 🔶 P9 | |
| TOTP / passkeys | 🔶 P9 | |
| Audit log | ✅ P1 | Mutations |
| System settings | ✅ P6 | |

## Nodes

| Feature | Phase | Notes |
|---------|-------|-------|
| Node CRUD | ✅ P2 | |
| Enrollment tokens | ✅ P2 | |
| Outbound agent connection | ✅ P2 | |
| Heartbeat / online status | ✅ P2 | |
| Capabilities report | ✅ P2 | |
| Drain / disable | 🔶 P6 | |
| Multi-node | ✅ P2 | At least N nodes |

## Config & Deployments

| Feature | Phase | Notes |
|---------|-------|-------|
| Typed config model | ✅ P3 | |
| YAML renderer | ✅ P3 | Deterministic |
| Validator | ✅ P3 | |
| Immutable revisions | ✅ P3 | |
| Safe deploy transaction | ✅ P3 | |
| Rollback | ✅ P3 | |
| Config diff UI | 🔶 P6 | |
| Multi-protocol inbounds | 🔬 | After R&D |

## Users & Devices

| Feature | Phase | Notes |
|---------|-------|-------|
| Client accounts | ✅ P4 | |
| Traffic limits | 🔬 P4 | Depends on mihomo stats |
| max_devices | ✅ P4 | |
| Soft fingerprint | ✅ P4 | |
| Per-device credentials | ✅ P4 | Protocol-dependent |
| Token rotation | ✅ P4 | |
| Device revoke | ✅ P4 | |

## Subscriptions

| Feature | Phase | Notes |
|---------|-------|-------|
| Separated sub portal | ✅ P5 | |
| Mihomo YAML output | ✅ P5 | |
| QR / import buttons | ✅ P5 | |
| Status page | ✅ P5 | |
| Rate limiting | ✅ P5 | |
| Templates | ✅ P5 | Global default |
| Clash output | 🔶 | If compatible |
| sing-box JSON | ❌ | Not MVP |

## UI

| Feature | Phase | Notes |
|---------|-------|-------|
| Dark-first dashboard | ✅ P6 | |
| Nodes / users pages | ✅ P6 | |
| Deployments page | ✅ P6 | |
| Command palette | 🔶 P6 | |
| Full settings | 🔶 P6 | |

## Observability

| Feature | Phase | Notes |
|---------|-------|-------|
| Prometheus metrics | 🔶 P7 | |
| Traffic aggregation | 🔬 P7 | |
| Notifications | 🔶 P7 | |

## Updates

| Feature | Phase | Notes |
|---------|-------|-------|
| Signed manifests | 🔶 P8 | |
| Panel update plan | 🔶 P8 | |
| Agent/mihomo update | 🔶 P8 | |

## Deployment

| Feature | Phase | Notes |
|---------|-------|-------|
| Docker Compose demo | ✅ P1 | |
| Production panel stack | ✅ P1 | |
| Subscription-only stack | 🔶 | |
| Node stack | ✅ P2 | |
| Kubernetes | ❌ | |

## Related

- [mvp.md](mvp.md)
- [BACKLOG.md](../../BACKLOG.md)
