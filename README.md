# KnowledgeForge AI

KnowledgeForge AI is a production-oriented AI platform for working with organizational knowledge — asking questions, searching documents, organizing collections, and operating from a unified product surface.

This repository is a **pnpm + Turborepo monorepo**. Applications and shared libraries grow by deliberate foundations, not speculative scaffolding.

## Vision

Build a reliable AI knowledge workspace where teams can:

- Chat with grounded answers over their content
- Upload and manage documents
- Search across knowledge
- Organize collections
- Operate day-to-day from a clear dashboard and settings

The long-term shape is a web client, an API service, and background workers — each with a hard ownership boundary.

## Current status

**Foundation B is implemented** and ready for review/merge on `feature/foundation-b-web`.

| Layer                                         | Status              |
| --------------------------------------------- | ------------------- |
| Monorepo workspace (pnpm + Turborepo)         | Done (Foundation A) |
| Next.js web app (`apps/web`)                  | Done (Foundation B) |
| NestJS API                                    | Not started         |
| Worker                                        | Not started         |
| Auth, domain features, design system packages | Not started         |

`apps/web` is a production-ready **foundation shell**: typed, linted, buildable, Tailwind-styled App Router on port `3000`. It is not the full product UI.

## Repository structure

```text
apps/web/                 # Next.js App Router web application
apps/                     # Future deployables (api, worker)
packages/                 # Future shared libraries
docs/architecture/adr/    # Architecture Decision Records
infra/                    # Future Docker / Postgres / ops
tooling/                  # Future DX scripts / generators
.github/                  # Future CI workflows
```

## Technology stack

| Area            | Choice                                     |
| --------------- | ------------------------------------------ |
| Workspace       | pnpm workspaces                            |
| Task runner     | Turborepo                                  |
| Web framework   | Next.js (App Router)                       |
| Language        | TypeScript                                 |
| Styling         | Tailwind CSS                               |
| Node            | `>=24` (see root `package.json` `engines`) |
| Package manager | pnpm 11+ (`packageManager` field)          |

Libraries planned for later foundations (not installed yet): shadcn/ui, TanStack Query, React Hook Form, Zod.

## Architecture overview

```text
Browser → apps/web (UI) → apps/api (future) → data / apps/worker (future)
```

- **`apps/web`** owns presentation and browser UX. See [`apps/web/ARCHITECTURE.md`](apps/web/ARCHITECTURE.md).
- **`apps/api`** (future) owns domain APIs and business rules.
- **`apps/worker`** (future) owns async jobs (for example, document ingestion).
- Decisions are recorded under [`docs/architecture/adr/`](docs/architecture/adr/).

Web pages compose UI; they do not own domain business logic.

## Development workflow

### Prerequisites

- Node.js 24+
- pnpm 11+

### Setup

```bash
pnpm install
```

### Common commands

| Script                              | Purpose                           |
| ----------------------------------- | --------------------------------- |
| `pnpm dev`                          | Run package `dev` tasks via Turbo |
| `pnpm build`                        | Production builds                 |
| `pnpm lint`                         | Lint all packages                 |
| `pnpm typecheck`                    | Typecheck all packages            |
| `pnpm format` / `pnpm format:check` | Prettier                          |
| `pnpm clean`                        | Clean package build outputs       |

Web only:

```bash
pnpm --filter web dev
```

Open [http://localhost:3000](http://localhost:3000).

## Branch strategy

```text
main → dev → feature/*
```

1. Branch from **`dev`**
2. Implement on **`feature/<name>`**
3. Open a PR into **`dev`**
4. Promote **`dev` → `main`** through the release process

Do not implement features directly on `main` or `dev`.

## Foundations completed

| Foundation | Deliverable                                                                              |
| ---------- | ---------------------------------------------------------------------------------------- |
| **A**      | pnpm workspace, Turborepo pipelines, root tooling (Prettier, EditorConfig, env template) |
| **B**      | `apps/web` — Next.js App Router + TypeScript + Tailwind; bootable `/` route              |

## Roadmap (high level)

Later foundations will introduce, in order of need:

1. Shared tooling packages (when a second TypeScript package appears)
2. UI primitives (shadcn/ui)
3. Authentication
4. Authenticated app shell and dashboard
5. Domain surfaces: documents, chat, search, collections, settings
6. Cross-cutting data/forms hardening (TanStack Query, RHF, Zod)
7. API service, worker, and infrastructure

Each foundation adds only the folders and dependencies that milestone requires (YAGNI).

## Documentation

- [`apps/web/ARCHITECTURE.md`](apps/web/ARCHITECTURE.md) — web app boundaries
- [`docs/architecture/adr/`](docs/architecture/adr/) — Architecture Decision Records
