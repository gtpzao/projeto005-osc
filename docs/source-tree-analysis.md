# OSC - Source Tree Analysis

**Date:** 2026-07-10

## Overview

OSC is a large TypeScript workspace organized as a top-level monorepo around a single control-plane application. The root houses runtime code, UI, CLI, internal packages, generated/public docs, Docker assets, and bundled starter companies for initial bootstrapping.

## Multi-Part Structure

This project is organized into five practical parts:

- **Server** (`server/`): API, auth, plugin runtime, heartbeats, orchestration
- **UI** (`ui/`): React dashboard and board workflows
- **CLI** (`cli/`): onboarding and operator commands
- **Workspace packages** (`packages/`): adapters, DB, shared code, SDKs, plugin packages
- **Starter companies** (`starter-companies/`): bundled ORK/BMAD company templates

## Complete Directory Structure

```text
osc-work/
  .agents/
  _bmad/
  _bmad-output/
  cli/
    src/
  doc/
  docker/
  docs/
  evals/
  packages/
    adapters/
    adapter-utils/
    db/
    mcp-server/
    plugins/
      sdk/
      plugin-llm-wiki/
      plugin-workspace-diff/
      paperclip-plugin-fake-sandbox/
      create-paperclip-plugin/
      examples/
      sandbox-providers/
    shared/
    skills-catalog/
    teams-catalog/
  report/
  scripts/
  server/
    src/
      routes/
      services/
      middleware/
      lib/
      __tests__/
  starter-companies/
    birck/
    software-factory-method/
  tests/
    e2e/
    release-smoke/
  tools/
  ui/
    src/
      components/
      pages/
      lib/
      hooks/
      plugins/
      styles/
    storybook/
```

## Critical Directories

### `server/src`

Core control-plane implementation.

**Purpose:** Hosts HTTP routes, startup logic, plugin runtime, environment execution, heartbeats, approvals, goals, costs, and project/workspace orchestration.
**Contains:** 566 source files plus tests and route/service layers.
**Entry Points:** `server/src/index.ts`
**Integration:** Consumes `@paperclipai/db`, `@paperclipai/shared`, adapter packages, and `@paperclipai/plugin-sdk`.

### `ui/src`

SPA board and operator interface.

**Purpose:** Provides the visible management surface for companies, agents, issues, goals, costs, plugins, secrets, and runtime settings.
**Contains:** 776 files with many route/page components and tests.
**Entry Points:** `ui/src/main.tsx`
**Integration:** Served through server-side Vite dev middleware in local development.

### `cli/src`

Command-line entry surface.

**Purpose:** Handles onboarding, instance configuration, diagnostics, and local runtime lifecycle.
**Contains:** 130 files.
**Entry Points:** `cli/src/index.ts`
**Integration:** Wraps server/runtime flows and shares workspace packages.

### `packages/db`

Database package.

**Purpose:** Centralizes DB runtime config, migrations, schema, and embedded Postgres behavior.
**Contains:** Drizzle config, migration scripts, embedded/external DB logic.
**Integration:** Used by both CLI/startup flows and server runtime boot.

### `packages/plugins/sdk`

Plugin SDK package.

**Purpose:** Defines worker-side and UI-side plugin interfaces and the dev server binary.
**Contains:** `src/index.ts`, UI SDK subpaths, bundler helpers, dev server entry.
**Integration:** Required by server plugin loading and many plugin/example packages.

### `packages/adapters`

Adapter packages for local/cloud AI runtimes.

**Purpose:** Isolates runtime-specific behavior for Claude, Codex, Cursor, Gemini, Grok, OpenClaw, OpenCode, ACPX, and PI integrations.
**Contains:** One package per adapter.
**Integration:** Imported by server and exposed through management/config flows.

### `starter-companies`

Bundled company templates.

**Purpose:** Seeds a new local instance with ORK/BMAD-flavored organizations, agents, and skill packs.
**Contains:** `birck/` and `software-factory-method/` starter sets with agents, skills, images, and `.paperclip.yaml`.
**Integration:** Loaded by `server/src/services/bundled-company-starters.ts`.

### `docs` and `doc`

Human-facing documentation.

**Purpose:** Split between end-user/product docs and developer-oriented internal docs.
**Contains:** deploy guides, adapter docs, architecture docs, quickstarts, and development notes.
**Integration:** These docs are a primary input for brownfield work because they describe intended system behavior.

### `docker`

Containerized runtime helpers.

**Purpose:** Provides development and quickstart compose definitions.
**Contains:** `docker-compose.yml` with local Postgres and server, plus quickstart compose and related assets.
**Integration:** Used in this brownfield run to provide a working local PostgreSQL instance when embedded Postgres was blocked.

## Entry Points

- **Main server entry:** `server/src/index.ts`
- **Main UI entry:** `ui/src/main.tsx`
- **CLI entry:** `cli/src/index.ts`
- **Dev runner:** `scripts/dev-runner.ts`
- **Starter manifests:** `starter-companies/*/.paperclip.yaml`

## File Organization Patterns

- Routes and route-adjacent policies live in `server/src/routes/`
- Deeper runtime logic is concentrated in `server/src/services/`
- UI screens are strongly page-oriented under `ui/src/pages/`
- Shared abstractions are broken out into workspace packages instead of local duplication
- Plugin-specific logic is grouped under `packages/plugins/*`
- Starter-company operational content is treated as repository content, not runtime data only

## Key File Types

### TypeScript source

- **Pattern:** `**/*.ts`, `**/*.tsx`
- **Purpose:** Main implementation, tests, and tooling
- **Examples:** `server/src/index.ts`, `ui/src/main.tsx`, `cli/src/index.ts`

### Markdown docs

- **Pattern:** `**/*.md`
- **Purpose:** Product docs, dev guides, starter-company docs, BMAD skills
- **Examples:** `README.md`, `doc/DEVELOPING.md`, `docs/guides/osc-local-runtime.md`

### Workspace manifests

- **Pattern:** `package.json`, `pnpm-workspace.yaml`
- **Purpose:** Monorepo wiring and scripts
- **Examples:** root `package.json`, `ui/package.json`, `packages/plugins/sdk/package.json`

### Docker manifests

- **Pattern:** `docker/*.yml`
- **Purpose:** Local DB/server orchestration
- **Examples:** `docker/docker-compose.yml`, `docker/docker-compose.quickstart.yml`

## Asset Locations

- **Images/screenshots:** `doc/assets/`, `screenshots/`, `starter-companies/*/images/`
- **Storybook/static UI assets:** `ui/storybook/`
- **Evaluation fixtures:** `evals/`

## Configuration Files

- **`package.json`**: root workspace scripts and install behavior
- **`pnpm-workspace.yaml`**: workspace membership rules
- **`.env.example`**: sample env values, including external Postgres example
- **`docker/docker-compose.yml`**: local Postgres and server container config
- **`vitest.config.ts`**: top-level test configuration
- **`tsconfig.base.json` / `tsconfig.json`**: repo-wide TS configuration

## Notes for Development

- The root `pnpm dev` path relies on `scripts/dev-runner.ts`.
- On this machine, `pnpm --filter @paperclipai/server exec tsx ...` did not resolve `tsx`, but calling the runner through `node cli/node_modules/tsx/dist/cli.mjs` worked.
- `@paperclipai/plugin-sdk` must have `dist/` built before the runtime can import plugin SDK modules successfully.
- A global `DATABASE_URL` environment variable can silently override the intended local dev mode.
- Embedded PostgreSQL is the documented default, but it may fail in administrative sessions; `docker/docker-compose.yml` provides a reliable fallback.

---

_Generated for BMAD brownfield context_
