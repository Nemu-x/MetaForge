# Subscription-Only Stack

## Purpose

Deploy the public Subscription Portal separately from the admin panel for:

- **Security isolation** — no admin bundle or routes on public edge
- **Scaling** — scale subscription traffic independently
- **Blast radius** — compromise of sub edge does not expose admin API

## Services

| Service | Required | Notes |
|---------|----------|-------|
| sub | Yes | Subscription portal app |
| redis | Optional | Rate limits, response cache |
| gateway | Optional | TLS termination |

## Data Access Model

**Preferred:** Subscription service calls API read endpoints or a dedicated read API — not direct write access to PostgreSQL.

**Options (to decide in implementation OpenSpec):**

| Model | Pros | Cons |
|-------|------|------|
| API read proxy | Strong boundary | Extra latency |
| Read replica DB | Fast reads | Broader DB exposure |
| Cached read model in Redis | Fast | Staleness |

MVP recommendation: API-based read model with Redis cache for generated YAML.

## Routes (Public Only)

- `GET /sub/:token` and format variants
- `GET /sub/:token/status`
- `POST /sub/:token/device/activate`
- Static assets for portal UI

**Must not expose:**

- `/api/auth/*` (admin)
- Admin UI static bundle
- OpenAPI admin docs

## Scaling

- Horizontal replicas behind gateway load balancer
- Stateless app instances; Redis for shared rate limit counters
- CDN for static assets (future)

## Environment Variables (Placeholder)

| Variable | Purpose |
|----------|---------|
| `SUB_PUBLIC_URL` | Public base URL |
| `API_INTERNAL_URL` | Internal API for read model |
| `REDIS_URL` | Cache and rate limits |
| `RATE_LIMIT_RPM` | Requests per minute per token |

## Security

- Rate limit all routes
- No debug endpoints in production
- Separate TLS cert/domain from admin
- WAF/CDN optional

## Compose Profile

Placeholder `deploy/compose/subscription/` to be added with `subscription-only` OpenSpec change.

## Related

- [docs/architecture/04-subscriptions.md](../architecture/04-subscriptions.md)
- ADR [0004-separate-subscription-portal](../adr/0004-separate-subscription-portal.md)
