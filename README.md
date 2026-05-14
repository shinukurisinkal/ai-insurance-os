# AI Insurance Business Operating System

Monorepo for the AI-powered insurance platform described in `docs/master-plan.md`.

## Prerequisites

- Node.js 20+
- PostgreSQL 15+ (local or hosted, for example Neon or Railway)

## Phase 0 setup

1. **Install dependencies** (from repository root):

   ```bash
   npm install
   ```

2. **Environment**: copy `.env.example` to `.env` in the repo root and set `DATABASE_URL` (and optional `PORT` / `CORS_ORIGIN`).

3. **Database**: generate the Prisma client and apply the initial schema:

   ```bash
   npm run db:generate
   npm run db:migrate
   ```

   On first run, Prisma will create the migration. For a throwaway local DB you can use `npm run db:push` instead of migrate.

4. **Run apps**:

   ```bash
   npm run dev:backend
   npm run dev:frontend
   ```

   - Frontend: [http://localhost:3000](http://localhost:3000)
   - Backend health: [http://localhost:4000/api/health](http://localhost:4000/api/health)

## Workspaces

This repository uses **npm workspaces**. Dependencies are mostly installed at the **repository root** `node_modules/`. The Next.js app sets `turbopack.root` to the monorepo root so Turbopack resolves `react` and other hoisted packages correctly.

| Package | Path | Role |
|--------|------|------|
| `frontend` | `frontend/` | Next.js App Router UI |
| `backend` | `backend/` | Express REST API |
| `@ai-insurance-os/database` | `database/` | Prisma schema and shared client |

## GitHub

Initialize git locally when available (`git init`), then create a remote and push. A root `.gitignore` is included.
