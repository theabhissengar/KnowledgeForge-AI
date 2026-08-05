# Web Application Architecture

Package: `apps/web`  
Runtime: Next.js App Router

## Purpose

`apps/web` is the KnowledgeForge AI user-facing application. It delivers the browser UI, owns client navigation and presentation, and is the only deployable frontend in the monorepo.

## Responsibilities

- Render routes and layouts with the Next.js App Router
- Own presentation, interaction, and client-side UX state
- Call the backend API over HTTP for domain operations (when the API exists)
- Enforce UI-level access gates once authentication is introduced
- Host static assets and frontend configuration required to run the web app

## What MUST belong in this app

- App Router pages, layouts, and route-level UI
- Feature UI modules for product surfaces (chat, documents, search, etc.) when those milestones land
- Frontend-only utilities (styling helpers, form wiring, query clients)
- Auth cookie/session bridge Route Handlers that exist solely to support the browser
- Design-system and layout components used by the web UI

## What MUST NOT belong in this app

- Domain business rules (ingestion policy, ranking, authorization decisions, billing logic)
- Database access, Prisma models, or direct datastore clients
- Long-running jobs, queues, or document processing pipelines
- Shared backend libraries that also belong to `apps/api` or `apps/worker`
- A second general-purpose REST API that duplicates NestJS endpoints

## Communication boundaries with the API

```text
Browser  →  apps/web (UI)  →  apps/api (NestJS)  →  data / workers
```

- The web app is a consumer of `apps/api`. It does not own the domain API surface.
- Prefer calling NestJS over inventing Next.js Route Handlers for CRUD or domain workflows.
- Next.js Route Handlers are reserved for thin browser concerns (for example, setting httpOnly session cookies).
- API contracts should be validated at the boundary; UI layers should not re-implement server rules.

## Why business logic stays out of `page.tsx`

`page.tsx` files are routing and composition layers. They should assemble feature UI and load data through dedicated modules.

Putting business logic in pages:

- Couples product rules to the router
- Makes features hard to reuse across routes
- Blurs the boundary with the API
- Slows refactors when layouts or URLs change

Feature modules (`features/*` in later milestones) own UI behavior; pages import and compose them.

## Future responsibilities (not implemented yet)

These belong in `apps/web` when their milestones ship — they are not present in Foundation B:

| Surface            | Responsibility                                               |
| ------------------ | ------------------------------------------------------------ |
| Chat UI            | Conversation list, message rendering, streaming presentation |
| Dashboard          | Authenticated home and summary widgets                       |
| Search UI          | Query input, results, filters                                |
| Document Upload UI | Upload interaction and job-status presentation               |
| Settings           | Profile and preference screens                               |

## Folder ownership philosophy

- Create folders when a real feature needs them (YAGNI).
- `app/` owns routing only.
- Feature modules own domain UI, hooks, and feature-local API calls.
- Shared `components/` and `lib/` exist only for cross-feature reuse.
- Do not reserve empty trees for future domains.

## Public API of this application

Foundation B exposes:

| Surface         | Description                                                                      |
| --------------- | -------------------------------------------------------------------------------- |
| `GET /`         | Bootable smoke/home page proving the app runs                                    |
| Package scripts | `dev`, `build`, `start`, `lint`, `typecheck`, `clean` via workspace filter `web` |
| HTTP port       | `3000` by default (`WEB_PORT` documented in `.env.example`)                      |

There is no public domain API from this package. Backend contracts will live on `apps/api`.
