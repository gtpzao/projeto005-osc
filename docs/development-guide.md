# OSC - Development Guide

**Date:** 2026-07-10

## Goal

This guide captures the practical setup that worked for the OSC fork in this environment, including the deviations from the nominal README quickstart.

## Nominal Local Flow

Repository docs expect the following:

```bash
pnpm install
pnpm dev
```

Documented expectation:

- embedded PostgreSQL when `DATABASE_URL` is unset
- UI and API served locally from the same runtime

## What Actually Happened on This Machine

Three environment-specific blockers appeared:

1. The root `pnpm dev` path failed because `pnpm --filter @paperclipai/server exec tsx ...` did not resolve `tsx` on this Windows environment.
2. A global shell `DATABASE_URL=file:./dev.db` overrode the intended local DB mode.
3. Embedded PostgreSQL refused to start because the process was running in an administrative session.

The working path below is therefore the reliable one for this machine.

## Working Setup

### 1. Install dependencies

```bash
corepack pnpm install --reporter append-only --fetch-timeout 600000
```

Notes:

- Running on `C:` was materially faster than installing on `Q:` because workspace link creation on `Q:` was extremely slow.
- Install completed with warnings around `paperclip-plugin-dev-server` bin generation before the SDK build, which were non-fatal.

### 2. Build the plugin SDK

```bash
corepack pnpm --filter @paperclipai/plugin-sdk ensure-build-deps
corepack pnpm --filter @paperclipai/plugin-sdk build
```

Why:

- `server` imports `@paperclipai/plugin-sdk/dist/index.js`
- without this build, startup fails with `ERR_MODULE_NOT_FOUND`

### 3. Start local PostgreSQL via Docker

Because embedded Postgres failed in this shell, the local compose DB was used instead.

```bash
$env:BETTER_AUTH_SECRET='paperclip-dev-secret'
docker compose -f docker/docker-compose.yml up -d db
```

The compose file provisions:

- user: `paperclip`
- password: `paperclip`
- database: `paperclip`
- host port: `5432`

### 4. Launch the local dev runner

```bash
$env:DATABASE_URL='postgres://paperclip:paperclip@127.0.0.1:5432/paperclip'
node cli/node_modules/tsx/dist/cli.mjs scripts/dev-runner.ts dev
```

Why this path:

- it bypasses the broken root `pnpm dev` wrapper
- it still uses the repository's intended dev runner behavior
- it applies migrations and starts the full local runtime

## Observed Successful Runtime

Successful boot in this brownfield run showed:

- DB migrations applied: `104 pending migration(s)`
- default starter imported into empty instance: `birck`
- server bind: `127.0.0.1:3000`
- mode: `external-postgres`
- deploy mode: `local_trusted`

Validation performed:

- `GET /` -> `200`
- `GET /api/health` -> `200`

## Useful Commands

### Development

```bash
corepack pnpm dev:list
corepack pnpm dev:stop
corepack pnpm storybook
```

### Tests

```bash
corepack pnpm test
corepack pnpm test:e2e
corepack pnpm test:release-smoke
```

### If you want to retry embedded PostgreSQL

Use a non-administrative shell and make sure `DATABASE_URL` is fully unset:

```bash
Remove-Item Env:DATABASE_URL -ErrorAction SilentlyContinue
node cli/node_modules/tsx/dist/cli.mjs scripts/dev-runner.ts dev
```

If embedded Postgres still fails, continue using the Docker DB path above.

## Brownfield Risks to Keep in Mind

- Environment variables from the host shell can silently alter startup mode.
- Runtime success depends on plugin SDK build artifacts being present.
- The root dev command path is currently fragile on this Windows setup.
- Startup behavior differs depending on whether embedded or external Postgres is in use.

---

_Generated for BMAD brownfield context_
