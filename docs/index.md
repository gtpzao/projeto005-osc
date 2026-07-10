# OSC Documentation Index

**Type:** Multi-part TypeScript monorepo
**Primary Language:** TypeScript
**Architecture:** Paperclip control-plane fork with OSC/ORK customization
**Last Updated:** 2026-07-10

## Project Overview

OSC is a customized Paperclip fork focused on local-first AI company orchestration. It keeps the original Paperclip control plane model, but ships OSC-specific defaults around ORK visual flows, bundled BMAD starters, and local/free-entry adapter paths.

The repository is a `pnpm` workspace monorepo. The main runtime is an Express-based server with Vite dev middleware for the React UI. The repo also includes a publishable CLI, shared workspace packages, local adapter packages, plugin SDK and example plugins, plus starter company templates that bootstrap BMAD-style organizations on first run.

## Project Structure

This project consists of five practical parts:

### Server

- **Type:** API/control plane
- **Location:** `server/`
- **Tech Stack:** TypeScript, Express, Drizzle ORM, Better Auth, embedded/external PostgreSQL
- **Entry Point:** `server/src/index.ts`

### UI

- **Type:** Browser client
- **Location:** `ui/`
- **Tech Stack:** React 19, Vite, React Router, TanStack Query, Tailwind CSS 4
- **Entry Point:** `ui/src/main.tsx`

### CLI

- **Type:** Operator/bootstrap CLI
- **Location:** `cli/`
- **Tech Stack:** TypeScript, Commander, tsx, esbuild
- **Entry Point:** `cli/src/index.ts`

### Workspace Packages

- **Type:** Shared libraries, adapters, plugin SDK, catalogs
- **Location:** `packages/`
- **Tech Stack:** TypeScript workspace packages
- **Entry Point:** Multiple package-level entry points

### Starter Companies

- **Type:** Bundled company templates and BMAD skills
- **Location:** `starter-companies/`
- **Tech Stack:** Markdown, YAML-like config, skill packs, agent definitions
- **Entry Point:** `starter-companies/*/.paperclip.yaml`

## Cross-Part Integration

The `cli` bootstraps and manages the local instance lifecycle. The `server` is the main control plane and loads shared packages, adapters, plugins, and bundled company starters. The `ui` is served through the server in dev middleware mode. Workspace packages provide the runtime contracts used by both UI and server, while `starter-companies/` seeds an initial BMAD/ORK organization on first boot.

## Quick Reference

### Server Quick Ref

- **Stack:** Express + Drizzle + Better Auth + adapter/plugin runtime
- **Entry:** `server/src/index.ts`
- **Pattern:** Monolithic control-plane service over modular workspace packages

### UI Quick Ref

- **Stack:** React + Vite + React Router + TanStack Query
- **Entry:** `ui/src/main.tsx`
- **Pattern:** Single SPA served by server middleware during dev

### CLI Quick Ref

- **Stack:** Commander + tsx + esbuild
- **Entry:** `cli/src/index.ts`
- **Pattern:** Local operator CLI wrapping setup, diagnostics, and run commands

## Generated Documentation

### Core Documentation

- [Project Overview](./project-overview.md) - Executive summary and high-level architecture
- [Source Tree Analysis](./source-tree-analysis.md) - Annotated directory structure
- [Server Architecture](./architecture-server.md) - Control plane, database, plugins, heartbeats
- [UI Architecture](./architecture-ui.md) - SPA layout, route surfaces, state/data flow
- [Integration Architecture](./integration-architecture.md) - How the monorepo parts work together
- [Development Guide](./development-guide.md) - Practical setup and runtime notes for this environment
- [Project Parts Metadata](./project-parts.json) - Machine-readable project structure
- [Project Scan Report](./project-scan-report.json) - Machine-readable brownfield scan summary

## Existing Documentation

- [README.md](../README.md) - Product overview and quickstart
- [doc/DEVELOPING.md](../doc/DEVELOPING.md) - Dev workflow and environment expectations
- [guides/osc-local-runtime.md](./guides/osc-local-runtime.md) - OSC-specific local runtime guidance
- [deploy/database.md](./deploy/database.md) - Database mode expectations
- [deploy/local-development.md](./deploy/local-development.md) - Local dev behavior and bind presets

## Getting Started

### Prerequisites

- Node.js 20+
- `pnpm` 9.x via Corepack
- Docker Desktop if external local PostgreSQL is needed

### Setup

```bash
corepack pnpm install --reporter append-only --fetch-timeout 600000
corepack pnpm --filter @paperclipai/plugin-sdk ensure-build-deps
corepack pnpm --filter @paperclipai/plugin-sdk build
```

### Run Locally

Embedded PostgreSQL is the intended default when `DATABASE_URL` is unset, but this specific machine required an external local PostgreSQL because:

- a global `DATABASE_URL=file:./dev.db` was present in the shell environment
- embedded PostgreSQL refused to start under an administrative session

Working local run sequence used for this brownfield pass:

```bash
$env:BETTER_AUTH_SECRET='paperclip-dev-secret'
docker compose -f docker/docker-compose.yml up -d db
$env:DATABASE_URL='postgres://paperclip:paperclip@127.0.0.1:5432/paperclip'
node cli/node_modules/tsx/dist/cli.mjs scripts/dev-runner.ts dev
```

Observed runtime:

- UI: `http://127.0.0.1:3000`
- API health: `http://127.0.0.1:3000/api/health`

### Run Tests

```bash
corepack pnpm test
corepack pnpm test:e2e
```

## For AI-Assisted Development

When planning or implementing new work:

- **UI-only features:** Start with [UI Architecture](./architecture-ui.md) and [Source Tree Analysis](./source-tree-analysis.md)
- **Server/API features:** Start with [Server Architecture](./architecture-server.md) and [Development Guide](./development-guide.md)
- **Cross-cutting runtime or plugin changes:** Use [Integration Architecture](./integration-architecture.md)
- **Starter/BMAD/ORK changes:** Review `starter-companies/` plus [Project Overview](./project-overview.md)

---

_Documentation generated for BMAD brownfield context_
