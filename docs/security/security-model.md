# MetaForge Security Model

## Purpose

This document defines the security baseline, controls, and threat model for MetaForge. It extends [06-security.md](../architecture/06-security.md) with operational guidance.

## Security Baseline

### Authentication

- Password hashing: **Argon2id** preferred (bcrypt acceptable interim)
- Refresh token rotation on each use
- Session invalidation on logout and password change
- TOTP and passkeys: future hardening

### Authorization

- RBAC with permission checks on every mutating route
- Scoped API tokens with expiration
- Principle of least privilege default roles

### Transport

- TLS everywhere in production (gateway-terminated)
- HSTS on admin and subscription domains
- Agent outbound TLS with certificate verification

### Application

- CSRF protection for cookie-based admin auth
- CORS allowlist for admin UI origin only
- Trusted proxy configuration for correct client IP
- Rate limiting on `/api/auth/*` and `/sub/*`

### Data Protection

- Secrets encrypted at rest with `ENCRYPTION_KEY`
- Tokens stored as hashes (subscription, API, enrollment)
- IP/HWID/fingerprint stored as salted hashes where possible
- Audit metadata excludes raw secrets
- Generated configs redacted in logs

### Infrastructure

- Subscription service cannot access admin-only endpoints
- Node commands authenticated via node identity
- One-time enrollment tokens expire
- Update manifests cryptographically signed
- Backups encrypted or access-controlled

## Secret Handling

| Secret type | Storage | Transit |
|-------------|---------|---------|
| Admin password | Argon2id hash | TLS only |
| API token | Hash at rest | Bearer header |
| Subscription token | Hash at rest | URL path (HTTPS) |
| Proxy credential | Encrypted column | Generated configs only |
| JWT signing key | Env var | Internal |
| Encryption key | Env var | Internal |

Never commit `.env` files. Use `deploy/compose/.env.example` placeholders only.

## Node Security

1. Enrollment token is one-time, TTL-bound, hashed in DB.
2. Agent generates keypair; private key never leaves node.
3. API stores public key; verifies signed agent messages.
4. Config revisions signed by control plane; agent verifies before apply.
5. external-controller bound to `127.0.0.1` only.
6. Compromised node: disable, drain, rotate affected credentials.

## Subscription Security

- Long opaque tokens (UUID or high-entropy short token)
- Constant-time token lookup failure
- Uniform error responses to prevent enumeration
- Per-token and per-IP rate limits
- No admin API on subscription domain
- Device activation endpoint heavily rate limited
- Token rotation and per-device credential rotation supported

## HWID Realism

MetaForge does **not** claim perfect device DRM.

- Soft fingerprints are spoofable hints.
- Per-device credentials provide stronger isolation when protocol allows.
- Document client capabilities honestly in `11-rd-unknowns.md`.

## Threat Model

### 1. Leaked subscription token

- **Risk:** Unauthorized proxy access
- **Mitigation:** Rotate token; per-device creds; enforce max_devices; revoke devices
- **MVP:** Token rotation, device limits, blocked unknown devices
- **Future:** Anomaly detection, short-lived tokens

### 2. Shared subscription link

- **Risk:** Credential sharing at scale
- **Mitigation:** Per-device credentials; activation flow; soft fingerprint logging
- **MVP:** max_devices + per-device creds
- **Future:** Client-specific attestation (limited value)

### 3. Compromised node

- **Risk:** Secrets extraction, traffic interception
- **Mitigation:** Node revocation; credential rotation; minimal secret retention on disk
- **MVP:** Disable node; rotate creds for that node
- **Future:** Per-node secret scoping

### 4. Compromised admin account

- **Risk:** Full platform takeover
- **Mitigation:** RBAC; audit log; MFA; strong passwords
- **MVP:** Audit log; RBAC; session timeout
- **Future:** MFA/passkeys; IP allowlist

### 5. Malicious update manifest

- **Risk:** Supply chain attack
- **Mitigation:** Signature verification; digest pinning; admin approval
- **MVP:** Signed manifests; manual approval
- **Future:** Dual control; transparency log

### 6. Config injection

- **Risk:** Malformed or attacker-controlled YAML on nodes
- **Mitigation:** Typed renderer; validator; signed revisions; no string patching
- **MVP:** Schema + semantic validation
- **Future:** Agent sandbox validation

### 7. Token enumeration

- **Risk:** Brute force valid subscription tokens
- **Mitigation:** Rate limits; high-entropy tokens; uniform 404
- **MVP:** Rate limit + constant-time lookup
- **Future:** WAF; abuse alerts

### 8. Metrics/logs leaking secrets

- **Risk:** Proxy passwords in log aggregation
- **Mitigation:** Redaction middleware; logging standards; CI lint
- **MVP:** Redacted config in logs
- **Future:** Automated secret scanning

### 9. Public subscription domain attacked

- **Risk:** DDoS, scraping, injection
- **Mitigation:** Separate deployment; minimal surface; rate limits
- **MVP:** Rate limits; no admin routes
- **Future:** CDN edge caching for static; WAF

### 10. Agent impersonation

- **Risk:** Rogue agent receives configs
- **Mitigation:** Cryptographic enrollment binding; signed commands
- **MVP:** Keypair enrollment
- **Future:** mTLS; pinning

## Compliance Notes

MetaForge is infrastructure software. Operators are responsible for lawful use, data retention policies, and regional compliance. The platform provides audit logs and data export hooks for operator accountability.

## Related

- [06-security.md](../architecture/06-security.md)
- `openspec/specs/security/spec.md`
- `openspec/specs/hwid/spec.md`
