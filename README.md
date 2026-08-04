# KnowledgeForge AI

Production AI platform monorepo (pnpm + Turborepo).

## Foundation A (current)

This repository currently contains **workspace foundation only**:

- pnpm workspace (`pnpm-workspace.yaml`)
- Turborepo pipelines (`turbo.json`)
- Root tooling (Prettier, EditorConfig, env template)
- Empty top-level directories for future apps, packages, docs, infra, and CI

**Not included yet:** Next.js, NestJS, worker app, Prisma, Docker, AI libraries, or application logic.

## Repository layout

```text
apps/          # Future deployable applications (web, api, worker)
packages/      # Future shared libraries
docs/          # Architecture and project documentation
infra/         # Future Docker / Postgres / ops assets
tooling/       # Future DX scripts and generators
.github/       # Future CI workflows
```

## Prerequisites

- Node.js 20+
- pnpm 11+ (see `packageManager` in root `package.json`)

## Setup

```bash
pnpm install
```

## Scripts

| Script | Purpose |
|--------|---------|
| `pnpm dev` | Run `dev` across workspace packages (none yet) |
| `pnpm build` | Run `build` across workspace packages |
| `pnpm lint` | Run `lint` across workspace packages |
| `pnpm typecheck` | Run `typecheck` across workspace packages |
| `pnpm format` | Format files with Prettier |
| `pnpm format:check` | Check Prettier formatting |
| `pnpm clean` | Run package `clean` tasks via Turbo |

## Next foundations

Subsequent foundations will add shared configs, app shells, database, and infrastructure — without mixing those concerns into Foundation A.
