# web

KnowledgeForge AI Next.js application (Foundation B).

Architecture boundaries: [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Scripts

| Script                        | Purpose                    |
| ----------------------------- | -------------------------- |
| `pnpm --filter web dev`       | Start Next.js on port 3000 |
| `pnpm --filter web build`     | Production build           |
| `pnpm --filter web lint`      | ESLint                     |
| `pnpm --filter web typecheck` | TypeScript check           |
| `pnpm --filter web clean`     | Remove `.next`             |

From the repo root, `pnpm dev` / `pnpm build` / `pnpm lint` / `pnpm typecheck` run via Turborepo.
