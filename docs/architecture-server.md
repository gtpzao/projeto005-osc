# OSC - Server Architecture

**Date:** 2026-07-10
**Part:** Server
**Path:** `server/`

## Role in the System

The server is the operational core of OSC. It owns HTTP routing, auth, company/project/issue state, heartbeats, plugin loading, workspace/runtime orchestration, startup bootstrapping, and starter-company import.

In local development, the UI is served through the same server process using Vite middleware, so the control plane and operator interface remain same-origin.

## Startup Path

Observed boot sequence in this environment:

1. `scripts/dev-runner.ts` starts and selects `local_trusted`
2. DB migration status is checked and pending migrations are applied
3. `@paperclipai/plugin-sdk` is built when needed
4. The server boots from `server/src/index.ts`
5. The runtime imports the default ORK/BIRCK starter company into an empty instance
6. Plugin job coordinator, scheduler, loader, and dispatcher initialize
7. Server binds to loopback and serves UI/API together

Observed runtime output:

- **Mode:** `external-postgres`
- **Deploy mode:** `local_trusted`
- **Bind:** `127.0.0.1`
- **UI/API port:** `3000`

## Primary Layers

### Routes

`server/src/routes/` exposes the control plane surface. Key route families include:

- `health.ts`
- `auth.ts`, `authz.ts`, `access.ts`
- `agents.ts`, `approvals.ts`, `goals.ts`, `issues.ts`, `projects.ts`, `routines.ts`
- `companies.ts`, `company-skills.ts`, `teams-catalog.ts`
- `plugins.ts`, `plugin-ui-static.ts`
- `instance-settings.ts`, `instance-database-backups.ts`
- `execution-workspaces.ts`, `workspace-command-authz.ts`

### Services

`server/src/services/` contains most business logic and orchestration. Important clusters:

- **Agent runtime:** permissions, invokability, instructions, secret bindings
- **Company/project state:** companies, artifacts, portability, search, costs, goals
- **Execution/workspaces:** environment runtime, environment probes, workspace policy, execution allowlists
- **Plugin infrastructure:** loader, host services, event bus, tool dispatcher, local folder/env handling
- **Heartbeat layer:** scheduling, summaries, stop metadata, orchestration
- **Starter bootstrap:** bundled starter companies and default ORK/BIRCK import

### Data Layer

The server depends on `@paperclipai/db` for:

- runtime config resolution
- schema and migrations
- embedded vs external Postgres selection
- backup orchestration

The startup path is sensitive to `DATABASE_URL`; when set, the server explicitly chooses external PostgreSQL.

### Auth and Governance

Auth is handled through Better Auth and instance/company access logic. Governance flows appear through:

- approvals
- agent permissions
- instance settings
- role/member access services

## Runtime Model

OSC uses a single control-plane server process with modular runtime subsystems:

- HTTP API and UI middleware
- DB-backed persistent state
- heartbeat scheduler
- plugin job coordination
- environment/workspace execution policies
- local adapter registry

This keeps orchestration centralized, while workspace packages provide modular boundaries.

## Plugin Architecture

Plugin support is not bolted on; it is a core subsystem. The server:

- loads ready plugins
- dispatches plugin tools
- serves plugin UI/static assets
- manages plugin environment/runtime services
- coordinates plugin lifecycle jobs

The dependency on `@paperclipai/plugin-sdk/dist` means plugin SDK build artifacts are startup-critical in dev mode.

## Starter Company Bootstrap

On first empty local boot in this run, the server imported the default ORK company:

- **Starter ID:** `birck`
- **Company Name:** `BIRCK`
- **Imported:** 20 agents, 53 skills

That behavior is central to OSC's identity as a Paperclip fork with bundled BMAD/ORK operating defaults.

## Database Architecture Notes

Documented default:

- embedded PostgreSQL when `DATABASE_URL` is unset

Observed working path here:

- external local Docker PostgreSQL on `127.0.0.1:5432`

Practical risks:

- global shell `DATABASE_URL` can override local expectations
- embedded PostgreSQL can fail when the process runs in an administrative session

## Known Brownfield Friction

- Root `pnpm dev` script failed on Windows because the filtered `tsx` executable was not resolved.
- Direct `@paperclipai/server` dev start skipped the embedded DB orchestration logic and failed against missing/external DB assumptions.
- The stable local run path in this environment required calling `scripts/dev-runner.ts` directly with `cli/node_modules/tsx`.

## Extension Guidance

For new control-plane work:

- prefer route/service additions over ad hoc server-side scripts
- trace dependencies through `server/src/routes` -> `server/src/services` -> `packages/*`
- audit whether a change touches auth, plugin loading, heartbeat execution, or workspace runtime before implementing

---

_Generated for BMAD brownfield context_
