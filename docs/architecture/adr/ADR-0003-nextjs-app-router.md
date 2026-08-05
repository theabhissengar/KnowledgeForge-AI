# ADR-0003: Next.js App Router

- **Status:** Accepted
- **Date:** 2026-08-05

## Context

The KnowledgeForge AI frontend needs a modern React meta-framework with first-class TypeScript, nested layouts, server components, and a clear path to authenticated product surfaces (dashboard, chat, documents, search, settings).

## Decision

Build `apps/web` with **Next.js (App Router)** and TypeScript. The App Router (`app/`) is the only routing system; Pages Router is not used.

Foundation B ships the minimum App Router surface (`layout.tsx`, `page.tsx`, Tailwind baseline). Feature folders, auth middleware, and domain routes arrive in later milestones when needed.

## Consequences

- Nested layouts and route groups map cleanly to marketing / auth / app shells later.
- Server Components are the default; client boundaries are explicit.
- Team must follow App Router conventions (no `pages/` directory).
- Domain business logic stays out of route files; pages compose feature modules.

## Alternatives considered

| Alternative             | Why not                                                      |
| ----------------------- | ------------------------------------------------------------ |
| Next.js Pages Router    | Legacy model; weaker layout composition for this product     |
| Vite + React Router SPA | Would reimplement SSR/layout patterns we get from App Router |
| Remix                   | Viable, but Next.js is the chosen stack for this monorepo    |
