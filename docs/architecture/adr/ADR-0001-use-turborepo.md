# ADR-0001: Use Turborepo

- **Status:** Accepted
- **Date:** 2026-08-05

## Context

KnowledgeForge AI is a multi-application platform (web, API, worker) that needs shared tooling, consistent scripts, and efficient local/CI builds. A plain multi-package pnpm workspace alone does not provide task orchestration, caching, or a single entrypoint for `dev` / `build` / `lint` / `typecheck`.

## Decision

Use [Turborepo](https://turbo.build/) as the monorepo task runner on top of pnpm workspaces.

Root scripts delegate to Turbo (`turbo run <task>`). Pipeline definitions live in `turbo.json`, including Next.js `.next/**` build outputs.

## Consequences

- One command runs the same task across all packages that define it.
- Remote/local caching can speed CI as more packages appear.
- Packages must expose consistent script names (`dev`, `build`, `lint`, `typecheck`, `clean`).
- Contributors must understand Turbo task graphs in addition to pnpm filters.

## Alternatives considered

| Alternative                        | Why not                                                     |
| ---------------------------------- | ----------------------------------------------------------- |
| pnpm scripts + recursive `-r` only | No structured caching or dependency-aware task graph        |
| Nx                                 | Heavier platform; Turborepo is sufficient for current scope |
| Separate repos per app             | Duplicates tooling and slows cross-app changes              |
