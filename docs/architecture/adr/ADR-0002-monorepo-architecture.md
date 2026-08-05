# ADR-0002: Monorepo Architecture

- **Status:** Accepted
- **Date:** 2026-08-05

## Context

KnowledgeForge AI will include a Next.js web app, a NestJS API, and a background worker, plus shared libraries and infra. Splitting these into independent repositories early would slow foundation work and duplicate lint/format/CI configuration.

## Decision

Keep a single monorepo with clear top-level ownership:

```text
apps/        # Deployable applications (web today; api and worker later)
packages/    # Shared libraries (introduced when reuse is real)
docs/        # Architecture and ADRs
infra/       # Docker / ops assets (later)
tooling/     # DX scripts and generators (later)
```

pnpm workspaces link `apps/*` and `packages/*`. Foundations grow incrementally (YAGNI): no empty feature trees or unused shared packages.

## Consequences

- Cross-app refactors and shared conventions stay in one PR.
- Package boundaries must be enforced by convention and review (apps do not become a dumping ground).
- Lockfile and CI grow with the workspace; Turbo mitigates build cost.
- Publishing individual packages is not a day-one requirement.

## Alternatives considered

| Alternative                                       | Why not                                         |
| ------------------------------------------------- | ----------------------------------------------- |
| Polyrepo (web / api / worker separate)            | High coordination cost during early foundations |
| Single app directory with mixed backend/frontend  | Blurs deploy and ownership boundaries           |
| Packages-first monorepo (shared libs before apps) | Speculative abstraction before consumers exist  |
