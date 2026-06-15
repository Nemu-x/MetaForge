# ADR 0004: Separate Subscription Portal

## Status

Accepted

## Context

Subscription URLs are public-facing and high-traffic. Bundling subscription delivery with the admin panel increases risk: admin API exposure, larger attack surface, and harder scaling.

Inspired by industry patterns (without copying implementation), MetaForge needs clear separation between operator and end-user surfaces.

## Decision

MetaForge deploys the **Subscription Portal** as a separate application (`apps/sub`):

- Separate Docker image and Compose profile (`subscription-only` stack)
- Served on dedicated public domain (`sub.example.com`)
- No admin UI bundle or admin API routes on subscription domain
- Token-based public access only with rate limiting

Admin manages subscription tokens and templates via API; portal serves generated configs.

## Consequences

**Positive:**

- Smaller blast radius if public edge compromised
- Independent scaling of subscription traffic
- Clear security reviews per surface
- End users never load admin JavaScript

**Negative:**

- Additional service to deploy and monitor
- Read model sync between API and sub service must be designed
- Some configuration duplicated (domains, branding)

## Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| Single monolith app | Admin exposure risk; scaling coupling |
| Nginx-only sub routes to API | Still exposes admin API codebase paths if misconfigured |
| Static files only | Insufficient for device activation and status |

## References

- [docs/architecture/04-subscriptions.md](../architecture/04-subscriptions.md)
- [docs/deployment/subscription-stack.md](../deployment/subscription-stack.md)
