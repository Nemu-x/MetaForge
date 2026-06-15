# ADR 0005: OpenSpec-Driven Development

## Status

Accepted

## Context

MetaForge is a multi-component platform with security-sensitive behavior and mihomo R&D unknowns. Ad hoc feature development risks inconsistent architecture, undocumented capabilities, and scope creep.

The repository includes OpenSpec tooling (`openspec/config.yaml`, opsx skills) for spec-driven workflows.

## Decision

All MetaForge features follow the **OpenSpec change workflow**:

1. propose
2. specify (requirements/scenarios)
3. design
4. tasks
5. implement
6. test
7. document
8. archive

`openspec/` is tracked in git and is a source of truth alongside `docs/`. Baseline specs live in `openspec/specs/`; active work in `openspec/changes/`.

No runtime feature is "official" until specified and archived into baseline specs.

## Consequences

**Positive:**

- Traceable requirements for every feature
- AI agents and humans share explicit context (`AGENTS.md`, `MEMORY.md`)
- R&D unknowns captured before implementation claims
- Reviewable proposals before code investment

**Negative:**

- Higher upfront documentation cost
- Discipline required to avoid skipping spec for "small" changes
- OpenSpec CLI dependency for full workflow

## Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| README-only planning | Does not scale; no change isolation |
| GitHub issues only | Lacks structured requirements/scenarios |
| Code-first | Dangerous for security and mihomo capability claims |

## References

- [openspec/project.md](../../openspec/project.md)
- [AGENTS.md](../../AGENTS.md)
