# OSC - Integration Architecture

**Date:** 2026-07-10

## Overview

OSC is integrated as a tightly coupled monorepo rather than a set of separately deployed microservices. The control plane is centralized in the server, while the UI, CLI, adapters, plugins, DB layer, and starter-company bundles all plug into that center through workspace package boundaries.

## Major Integration Paths

### CLI -> Server Runtime

- The CLI package provides onboarding, diagnostics, configuration, and run commands.
- Local development commonly enters through CLI-owned tooling and scripts such as `scripts/dev-runner.ts`.
- The CLI depends on workspace packages including `@paperclipai/server`, `@paperclipai/db`, adapter packages, and shared utilities.

### Server -> Database Package

- The server depends on `@paperclipai/db` for runtime config, migration status, migrations, backup behavior, and embedded/external database selection.
- Startup mode is strongly shaped by whether `DATABASE_URL` is set.

### Server -> UI

- In local development, the UI is served through Vite dev middleware inside the server process.
- Same-origin service simplifies auth, API calls, and operator flows.
- The effective local runtime observed in this brownfield pass was `http://127.0.0.1:3000`.

### Server -> Adapter Packages

- Adapter packages in `packages/adapters/` define runtime integrations for local/cloud model providers.
- The UI surfaces configuration and management for these adapters, but orchestration lives in the server.

### Server -> Plugin SDK and Plugins

- The server imports `@paperclipai/plugin-sdk` and plugin packages directly.
- Plugin routes, plugin UI static assets, plugin tool dispatch, and plugin lifecycle jobs are all coordinated by server services.
- Missing `plugin-sdk` build artifacts block startup, which makes this dependency part of the critical integration path.

### Server -> Starter Companies

- The server imports starter companies from `starter-companies/`.
- On first local boot in this run, OSC automatically seeded the `birck` starter.
- This is the bridge between repository content and live runtime state.

## Runtime Dependencies Observed in Practice

### Required to boot successfully here

1. Install workspace dependencies with `pnpm`
2. Build `@paperclipai/plugin-sdk`
3. Provide a reachable PostgreSQL
4. Run `scripts/dev-runner.ts`

### Friction points

- The root `pnpm dev` wrapper did not resolve `tsx` properly on this Windows environment.
- Embedded PostgreSQL could not start under an administrative session.
- A global `DATABASE_URL` variable altered the expected default startup mode.

## Data and Control Flow Summary

```text
CLI / root scripts
  -> dev runner / operator commands
  -> DB migration/runtime setup
  -> server boot
  -> server mounts UI middleware
  -> server loads adapters/plugins/starters
  -> browser UI interacts with same-origin API
```

## Integration Boundaries Worth Respecting

- `packages/db` is the boundary for DB runtime rules
- `packages/shared` is the boundary for common types/helpers
- `packages/plugins/sdk` is the boundary for plugin contracts
- `packages/adapters/*` are the boundaries for runtime-specific adapter behavior
- `starter-companies/*` is the boundary for seeded operational content

## Practical Guidance for Changes

- Cross-cutting changes usually affect more than one part of the monorepo.
- UI work often implies matching route or auth changes.
- Runtime/bootstrap work often crosses root scripts, `cli`, `server`, and `packages/db`.
- Plugin-related work should assume both server and package-level impact.
- Starter-company changes should be validated against first-boot behavior, not just file structure.

---

_Generated for BMAD brownfield context_
