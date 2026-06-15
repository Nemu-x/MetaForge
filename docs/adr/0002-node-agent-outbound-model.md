# ADR 0002: Node Agent Outbound Model

## Status

Accepted

## Context

Proxy nodes often run behind NAT or strict firewalls. Traditional panels sometimes require inbound SSH or management ports, increasing attack surface and complicating enrollment.

MetaForge needs a secure, operator-friendly way for nodes to receive config revisions and report health without opening administrative inbound ports.

## Decision

The MetaForge Node Agent initiates **outbound** connections to the control plane API:

- MVP transport: HTTPS long-poll or WebSocket
- Enrollment via one-time token exchanged for cryptographic node identity
- No inbound management API on nodes by default
- Commands and config revisions delivered over the outbound channel

Future hardening may add gRPC with mTLS.

## Consequences

**Positive:**

- Reduced firewall configuration on nodes
- Clear security boundary: agent is client, API is server
- Aligns with desired-state pull model

**Negative:**

- API must maintain agent session state and command queues
- Outbound-only complicates some debugging scenarios (mitigated by agent log upload)
- Latency depends on poll/WebSocket interval

## Alternatives Considered

| Alternative | Why rejected as primary |
|-------------|-------------------------|
| Inbound agent API on node | Opens management port; higher attack surface |
| SSH + sed deployment | Violates safe revision model; ADR 0003 |
| Operator manual config copy | Not scalable; no audit trail |

## References

- [docs/architecture/03-node-agent.md](../architecture/03-node-agent.md)
