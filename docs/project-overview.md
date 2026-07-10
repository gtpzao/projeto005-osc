# OSC - Project Overview

**Date:** 2026-07-10
**Type:** Multi-part TypeScript monorepo
**Architecture:** Paperclip control-plane fork with OSC local-first customization

## Executive Summary

OSC is a Paperclip-derived orchestration platform for teams of AI agents. In this fork, the original Paperclip business-control-plane model remains intact, but the defaults are biased toward a lower-friction local setup: ORK-flavored onboarding, bundled BMAD starter companies, and local adapter defaults meant to avoid immediate paid-provider dependency.

Operationally, OSC is not a thin UI wrapper. It is a control plane with:

- company, project, issue, goal, and routine management
- agent registry, permissions, budgets, and heartbeat scheduling
- plugin loading and tool dispatch
- local or external PostgreSQL-backed runtime state
- a React/Vite board UI served together with the API during local development

## Project Classification

- **Repository Type:** `pnpm` workspace monorepo
- **Project Type(s):** Control plane server, SPA UI, CLI, workspace libraries, adapters, plugins, starter-company bundles
- **Primary Language(s):** TypeScript, Markdown
- **Architecture Pattern:** Single control-plane service over modular workspace packages

## Multi-Part Structure

This project consists of five distinct parts:

### Server

- **Type:** Runtime/API service
- **Location:** `server/`
- **Purpose:** Boots the control plane, exposes routes, owns auth, heartbeats, plugins, and runtime coordination
- **Tech Stack:** Express, Drizzle ORM, Better Auth, embedded/external PostgreSQL, tsx

### UI

- **Type:** Browser client
- **Location:** `ui/`
- **Purpose:** Operator dashboard for companies, issues, agents, workspaces, plugins, secrets, costs, and board chat
- **Tech Stack:** React 19, Vite, React Router, TanStack Query, Tailwind CSS 4

### CLI

- **Type:** Developer/operator CLI
- **Location:** `cli/`
- **Purpose:** Onboarding, diagnostics, configuration, and local runtime control
- **Tech Stack:** Commander, tsx, esbuild

### Workspace Packages

- **Type:** Shared internal packages
- **Location:** `packages/`
- **Purpose:** Provide adapters, DB package, plugin SDK, shared types/utilities, skills/team catalogs
- **Tech Stack:** TypeScript package workspace

### Starter Companies

- **Type:** Content/runtime starter bundles
- **Location:** `starter-companies/`
- **Purpose:** Seed preconfigured companies, agents, and BMAD skill packs into an empty local instance
- **Tech Stack:** Markdown, skill definitions, starter manifests

### How Parts Integrate

The root workspace coordinates all packages through `pnpm-workspace.yaml`. The `server` imports workspace packages directly in dev mode, including `@paperclipai/db`, adapter packages, `@paperclipai/plugin-sdk`, shared utilities, and starter-company loaders. The `ui` is served through the server's Vite middleware. The `cli` is the operator-facing entry point for setup and diagnostics. `starter-companies/` is consumed by the server bootstrap path to seed initial ORK/BMAD companies into a new local instance.

## Technology Stack Summary

### Server Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js + TypeScript |
| HTTP | Express 5 |
| DB access | Drizzle ORM + `postgres` |
| Auth | Better Auth |
| Image/files | Sharp, local storage layers |
| Scheduling/orchestration | Internal heartbeat, routines, plugin jobs |

### UI Stack

| Area | Technology |
| --- | --- |
| Framework | React 19 |
| Build/dev | Vite 6 |
| Routing | React Router 7 |
| Data/state | TanStack React Query |
| Editor/visuals | Lexical, MDXEditor, Mermaid |
| Styling | Tailwind CSS 4 |

### Workspace Packages

| Area | Technology |
| --- | --- |
| Adapters | Local/cloud adapter packages for Claude, Codex, Cursor, Gemini, Grok, OpenClaw, OpenCode, ACPX, PI |
| Plugins | SDK, built-in plugins, sandbox providers, examples |
| DB | Drizzle schema, migration runtime, embedded/external DB config |
| Shared | Types, utilities, cross-cutting helpers |

## Key Features

- Multi-company control plane with isolation and governance
- Agent org chart and role-based team setup
- Issue, goal, project, and workspace management
- Board chat and task/issue execution flows
- Local adapter ecosystem for multiple AI runtimes
- Built-in starter companies, including BMAD-heavy templates
- Plugin runtime with tool dispatch and lifecycle jobs
- Local-first deployment mode with loopback bind defaults

## Architecture Highlights

- The repo is designed around a central server process, not independent microservices.
- The UI is intentionally same-origin in local dev via Vite middleware in the API service.
- The DB layer supports embedded PostgreSQL fallback when `DATABASE_URL` is unset, but can cleanly switch to external PostgreSQL.
- Plugin infrastructure is first-class and woven into the control plane through dedicated routes and services.
- Starter-company content is treated as runtime bootstrap data, not just docs.
- OSC-specific behavior appears mainly in defaults and starter bootstrapping, not as a separate app split.

## Development Overview

### Prerequisites

- Node.js 20+
- Corepack-enabled `pnpm` 9.x
- Docker Desktop if external local Postgres is required

### Getting Started

Nominal repo docs expect:

- `pnpm install`
- `pnpm dev`

Observed reality for this environment:

- root `pnpm dev` failed on Windows because `pnpm --filter @paperclipai/server exec tsx ...` did not resolve `tsx`
- direct `server` boot required `@paperclipai/plugin-sdk` to be built first
- embedded PostgreSQL failed under an administrative session
- a global `DATABASE_URL=file:./dev.db` in the shell environment had to be overridden or removed

### Key Commands

#### Monorepo

- **Install:** `corepack pnpm install --reporter append-only --fetch-timeout 600000`
- **Build critical runtime dependency:** `corepack pnpm --filter @paperclipai/plugin-sdk build`
- **Test:** `corepack pnpm test`

#### Working local runtime

- **Start DB:** `docker compose -f docker/docker-compose.yml up -d db`
- **Run app:** `node cli/node_modules/tsx/dist/cli.mjs scripts/dev-runner.ts dev`

## Repository Structure

Top-level structure is intentionally broad:

- `server/` - main runtime and API
- `ui/` - browser application
- `cli/` - CLI entry point
- `packages/` - shared runtime packages, adapters, DB, plugins, SDK
- `starter-companies/` - ORK/BMAD bootstrap content
- `docs/` and `doc/` - product and developer documentation
- `docker/` - local DB/app compose definitions and related container assets

## Documentation Map

For detailed information, see:

- [index.md](./index.md) - Master documentation index
- [architecture-server.md](./architecture-server.md) - Server/control-plane internals
- [architecture-ui.md](./architecture-ui.md) - UI route surface and client architecture
- [source-tree-analysis.md](./source-tree-analysis.md) - Directory structure and critical folders
- [development-guide.md](./development-guide.md) - Working setup notes from this environment

---

_Generated using the BMAD document-project intent for brownfield context_
