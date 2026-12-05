# sap_core

SAP Core is a modular-monolith ERP platform: one deployable Next.js application backed by one PostgreSQL database divided into ten logical schemas (`core`, `master_data`, `procurement`, `inventory`, `sales`, `finance`, `production`, `human_resources`, `integration`, `system`).

Authentication is Better Auth. Tenant authorization is enforced on the server per request, with PostgreSQL Row-Level Security as defense-in-depth. Only the `core` schema currently has models; the nine business schemas are reserved and empty.

## Stack

Pinned versions, as in `package.json`:

- Next.js `16.4.5`, React `19.2.3`, TypeScript `5.9.3`
- Prisma `7.10.1` (client generated to `src/generated/prisma`), PostgreSQL `17.6`
- Better Auth `1.7.17`, `@tanstack/react-query` `5.90.3`
- Node `>=26 <27` (`.nvmrc`), pnpm `10.20.0`

## Getting started

```bash
cp .env.example .env          # local development values only
docker compose up -d postgres  # PostgreSQL 17.6 on 127.0.0.1:5433
pnpm install --frozen-lockfile
pnpm db:validate
pnpm db:generate
pnpm db:migrate:deploy
pnpm db:status
pnpm dev                       # http://127.0.0.1:3000
```

The Compose database is a development convenience and is **never** a valid test target: the integration suites refuse it by port and name, and the isolated-environment runbook forbids it.

## Checks

```bash
pnpm lint
pnpm typecheck
pnpm build
```

`pnpm test:*` scripts cover unit, disposable-database and HTTP suites. All 30 of them run in one of the ten jobs in [`.github/workflows/validation.yml`](.github/workflows/validation.yml) on pull requests. Every suite that reaches a database refuses to run unless its own opt-in variable is set and its target matches the exact disposable URL CI provisions; there is no fallback target.

## Migration safety

- Migrations are forward-only: an applied migration is never edited or reverted.
- 16 forward migrations are checked in, from `20261106000513_phase_0_3_v01_initial` to `20261112120000_organization_name`; see `prisma/migrations`.
- The runtime role is not the migration owner. Application code never runs with migration or ownership privileges.

## Status

Phase 0.3 technical validation is `IN_PROGRESS`; V01–V03 are `PASS`, V04–V10 are `BLOCKED`. Phase 1 is blocked until the applicable gates are evidenced. The single source of truth for what exists is [`docs/phase-0.3/implementation-status-matrix.md`](docs/phase-0.3/implementation-status-matrix.md); the ordered work plan is [`docs/phase-0.3/master-implementation-roadmap.md`](docs/phase-0.3/master-implementation-roadmap.md), and the evidence tracker is [`docs/phase-0.3/01-validation-execution-register.md`](docs/phase-0.3/01-validation-execution-register.md).

A model, a route or a component existing is not implementation, and a check that was not run is reported as not run — never as passing.
