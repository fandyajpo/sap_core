# Phase 0.3 — Repository Baseline Assessment

**Assessment date:** 2026-11-11
**Repository:** `fandyajpo/sap_core`
**Branch inspected:** `feat/ui-quality-gate`
**Inspected HEAD:** `862eb005cd368c4bf4246c278cb049a3aadc6e46` (`test: tighten V04 integration safety guards`)
**Result:** Repository inventory **PASS**; the implementation surface now exists and is substantial. Implementation *validation* status is unchanged: V04–V10 remain **BLOCKED** as recorded in the [execution register](01-validation-execution-register.md).

---

## 0. Supersession notice

The 2026-11-06 version of this document recorded an **empty repository**: 65 entries, documentation only, no `package.json`, no `src/`, no Prisma schema, no migrations, no tests, no CI. That description is preserved in git history and is **no longer true**.

This rewrite replaces it with the current repository state. It is a source-inspection assessment only: **no test, build, migration, SQL statement, Docker command or database connection was executed to produce it.**

---

## 1. Scope and method

Inspected directly in the working tree:

- Git branch, HEAD, and working-tree state.
- `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `.nvmrc`.
- `prisma.config.ts`, `prisma/schema.prisma`, all 15 migration directories.
- Every API route handler under `src/app/api`.
- Every UI page under `src/app` and every component under `src/components`.
- Every server module under `src/lib`, including the authorization stack.
- All 29 test files, their npm scripts, and `.github/workflows/validation.yml`.
- Phase 0, 0.1, 0.2 and 0.3 architecture and closure documents.

Classification of behavior relies on **reading implementation files**, not on filenames. Where a claim depends on runtime behavior, it cites recorded CI or execution-register evidence and is marked as recorded, not re-executed.

---

## 2. Current repository state

| Item | Observed value |
|---|---|
| Branch | `feat/ui-quality-gate` |
| HEAD | `862eb00` (`test: tighten V04 integration safety guards`) |
| Upstream | `origin/feat/ui-quality-gate`, up to date as of last fetch |
| Modified tracked files | None |
| Untracked | `docs/research/` (research notes; not part of the build) |
| Recent history | UI quality gate (`7472834` design tokens → `862eb00` safety guards) |

The default branch for CI purposes is `main`; this audit was performed on the active feature branch, whose HEAD contains every migration, route and test described below.

### Repository size

| Area | Count |
|---|---|
| Prisma migrations | 15 |
| Prisma models | 23 (22 in `core`, 1 in `master_data`) |
| API route files | 9 (1 Better Auth handler + 8 organization-scoped handlers) |
| UI pages | 8 |
| Component modules | 8 (17 files) |
| Server modules in `src/lib` | 24 (server-only) |
| Client-data modules in `src/lib/client-data` | 15 |
| Test files | 29 `*.test.mjs` (+ 1 helper, + 1 types file) |
| CI jobs | 10 |

---

## 3. Actual technology stack

Derived from `package.json`, `.nvmrc`, `prisma.config.ts` and the lockfile.

### 3.1 Runtime and tooling

| Concern | Value | Source |
|---|---|---|
| Node | `>=26.0.0 <27`; `.nvmrc` = `26.0.0` | `package.json` engines, `.nvmrc` |
| Package manager | `pnpm@10.20.0` | `packageManager` field |
| Workspace | Single package (`packages: ['.']`) | `pnpm-workspace.yaml` |
| Lockfile | `pnpm-lock.yaml` present (5,279 lines) | repo root |
| Module system | ESM (`"type": "module"`) | `package.json` |
| TypeScript | `5.9.3` | `devDependencies` |
| ESLint | `9.39.1` + `eslint-config-next 16.4.5` | `devDependencies` |

### 3.2 Framework and libraries

| Concern | Value |
|---|---|
| Framework | `next 16.4.5` (App Router) |
| UI runtime | `react 19.2.3`, `react-dom 19.2.3` |
| Server state | `@tanstack/react-query 5.90.3` |
| Tables | `@tanstack/react-table 8.20.5` |
| Authentication | `better-auth 1.7.17` + `@better-auth/prisma-adapter 1.7.17` |
| ORM | `@prisma/client 7.10.1`, `prisma 7.10.1` (CLI) |
| Driver | `@prisma/adapter-pg 7.10.1`, `pg 8.16.3` |
| Env loading | `dotenv 17.2.3` |

`next.config.ts` is empty (`const nextConfig: NextConfig = {}`): no custom images, rewrites, headers, or experimental flags. There is **no `middleware.ts`**, so tenant context is established inside each protected route/service, never by global middleware.

**Notably absent: CASL.** The Phase 0 architecture makes CASL the application authorization engine (ADR-004, `docs/phase-0/06-authorization-specification.md`, P09 closure), but no `@casl/*` package is installed and no CASL import exists in `src`. Authorization is implemented with a hand-written policy core (`src/lib/authorization-policy-core.ts`). See finding **A-01** in the [audit findings](audit-findings.md).

### 3.3 Prisma configuration

```ts
// prisma.config.ts (abridged)
const migrationDatabaseUrl = process.env.MIGRATION_DATABASE_URL;
if (!migrationDatabaseUrl) throw new Error(...);
export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: { path: "prisma/migrations" },
  datasource: { url: migrationDatabaseUrl },
});
```

- Generator is the **new** `prisma-client` provider writing to `../src/generated/prisma` (gitignored), not the legacy `prisma-client-js` into `node_modules`.
- `previewFeatures = ["partialIndexes"]` enables the partial unique indexes used for membership "current slot" constraints.
- CLI credentials are separated from runtime credentials via `MIGRATION_DATABASE_URL`; the config comment correctly records that this is **secret-lifecycle separation only, not privilege separation** on Prisma Postgres.
- Runtime client construction (`src/lib/prisma.ts`) uses `PrismaPg` with `DATABASE_URL`, is marked `server-only`, and caches the instance on `globalThis` outside production.

---

## 4. Application structure

```
src/
  app/
    api/
      auth/[...all]/route.ts                 Better Auth handler
      organizations/[organizationId]/
        companies/[companyId]/route.ts       GET company
        companies/[companyId]/plants/[plantId]/route.ts   GET plant
        members/route.ts                     GET members
        roles/route.ts                       GET, POST
        roles/[roleDefinitionId]/revisions/route.ts  POST
        roles/assignments/route.ts           GET, POST
        deny-policies/route.ts               GET, POST
        deny-policies/[policyId]/route.ts    PATCH
    account/page.tsx                         profile
    organizations/[organizationId]/
      members/page.tsx                       members view
      roles/page.tsx                         roles view
      role-assignments/page.tsx              assignments view
    sign-in/page.tsx  register/page.tsx      Better Auth forms
    page.tsx                                 authenticated landing
    ui-showcase/page.tsx                     design-system showcase
    layout.tsx  providers.tsx  globals.css   shell + tokens + themes
  components/                                auth, data-table, members, roles, assignments, showcase
  lib/
    auth.ts auth-client.ts auth-session.ts   identity/session
    prisma.ts scoped-access.ts               DB boundaries
    authorization-policy-core.ts             pure decision function
    authorization-grant-loader.ts            persisted grant + DENY loading
    tenant-authorization.ts                  requireTenantPermission
    verified-session-lock.ts                 FOR SHARE session revalidation
    tenant-target-context*.ts                ancestry resolution
    organization-members-reader*.ts          member read
    tenant-resource-reader.ts                company/plant read
    scoped-access-service.ts                 membership/assignment lifecycle
    role-definition-service.ts               role governance core
    role-assignment-service.ts               assignment core
    role-assignment-authorization-core.ts    assignment authorization
    tenant-*.ts                              transaction-bound production adapters
    client-data/                             fetch client, contracts, React Query hooks
```

### 4.1 Layering discipline actually present

- **Server-only boundaries are enforced, not merely documented.** `prisma.ts`, `scoped-access.ts`, `tenant-authorization.ts`, `tenant-resource-reader.ts`, `organization-members-reader.ts`, `authorization-grant-loader.ts` and `verified-session-lock.ts` all begin with `import "server-only"`. `tests/v04-server-boundary.unit.test.mjs` asserts this.
- **Pure core / adapter split** is used consistently: `authorization-policy-core.ts` is a pure function; `authorization-grant-loader.ts` does SQL only; `tenant-*.ts` adapters bind a verified session to a transaction.
- **The unbound persistence façade is gone.** `scoped-access.ts` exports only `createSessionBoundScopedAccessDatabase(identity)`, which acquires the session lock inside the same transaction. Historical audit finding F-01 remains closed (see [readiness audit](v04-foundation-readiness-audit-2026-11-10.md) §5).

### 4.2 Protected-request anatomy (verified in source)

Every protected read and mutation follows the same order in one Prisma transaction:

1. `getCurrentSession()` — Better Auth resolves the session **before** the transaction opens.
2. `prisma.$transaction(...)` opens.
3. `requireTenantPermission(tx, session, request, permission)`:
   a. rejects a missing session (`UNAUTHENTICATED`);
   b. `lockVerifiedSessionRow` revalidates and `FOR SHARE`s the exact `core.session` row, checking expiry with the **database** clock (`src/lib/verified-session-lock.ts`);
   c. sets transaction-local `app.user_id`;
   d. resolves membership + Company/Plant ancestry into a trusted context;
   e. sets transaction-local `app.organization_id`, `app.company_id`, `app.plant_id`;
   f. loads grants + DENY policies (locking assignment/membership/role/grant rows `FOR SHARE`);
   g. evaluates the decision and throws `TenantAuthorizationError` on denial.
4. The protected query runs in the same transaction, scoped by the resolved context IDs.
5. Commit.

This is the P04/P10 linearization the design documents require: session validity → tenant context → authorization → protected work, with authorization and the operation sharing one transaction client.

---

## 5. Database

### 5.1 Declared schemas

`datasource db { schemas = [...] }` declares ten schemas:

| Schema | Namespace | Tables/models today |
|---|---|---|
| `core` | created (migration 1/2) | 22 models — identity, tenancy, authorization, DENY, audit |
| `master_data` | created (migration 5) | 1 technical model (`ValidationReference`) — proof of concept only |
| `procurement` | created (migration 5) | none |
| `inventory` | created (migration 5) | none |
| `sales` | created (migration 5) | none |
| `finance` | created (migration 5) | none |
| `production` | created (migration 5) | none |
| `human_resources` | created (migration 5) | none |
| `integration` | created (migration 5) | none (reserved by decision) |
| `system` | created (migration 5) | none |

Only `core` carries real domain models. The other nine schemas exist as **empty PostgreSQL namespaces** — sufficient for V01 multi-schema validation, insufficient for any business module.

### 5.2 `core` models (22)

Identity (Better Auth mapping): `User`, `Session`, `Account`, `Verification`.
Tenancy: `Organization`, `Company`, `Plant`, `OrganizationMembership`, `CompanyMembership`, `PlantAssignment`.
Authorization: `PermissionDefinition`, `PermissionDelegationPolicy`, `RoleDefinition`, `RolePermissionGrant`, `OrganizationRoleAssignment`, `CompanyRoleAssignment`, `PlantRoleAssignment`.
Governance/audit: `RoleDefinitionAudit`, `BreakGlassAccessAudit`, `TenantDenyPolicy`, `TenantDenyAuditEvent`.
Technical: `ValidationRecord`.

Enforced integrity highlights visible in the schema:

- `Session.userId` / `Account.userId` are `onDelete: Restrict` (P05 X06).
- Composite unique targets (`company_organization_id_id_key`, `plant_organization_company_id_key`, membership composite keys) exist to make the X01–X05 composite FKs possible.
- Partial unique indexes implement "one current slot per user": `organization_membership_user_slot_key`, `company_membership_user_company_current_key`, `plant_assignment_user_plant_current_key`.
- `RoleDefinition` has `@@unique([id, scope])` so typed assignment FKs cannot attach a role to the wrong scope, plus a partial unique on `(scope, code)` for SYSTEM roles.

### 5.3 Migrations (15, forward-only)

| # | Migration | Purpose |
|---|---|---|
| 1 | `20261106000513_phase_0_3_v01_initial` | Initial `core` technical tables |
| 2 | `20261106001500_create_schemas_prerequisite` | `core` namespace |
| 3 | `20261106002304_phase_0_3_v02_cross_schema_relation` | Cross-schema FK proof |
| 4 | `20261106010425_phase_0_3_v03_better_auth_identity` | Better Auth identity tables |
| 5 | `20261106080734_create_remaining_schemas` | The nine remaining namespaces |
| 6 | `20261106090000_p05_x06_restrict_auth_user_deletion` | X06 RESTRICT on identity FKs |
| 7 | `20261107112700_v0451_tenant_scope_schema` | Organization/Company/Plant/membership/assignment |
| 8 | `20261107130000_d7_typed_role_assignments` | Typed role assignment tables + history protection |
| 9 | `20261108130000_d8_role_definition_governance` | Role definition governance |
| 10 | `20261109120000_v04_permission_persistence` | Permission catalog + sealed snapshots |
| 11 | `20261109130000_v04_tenant_rls` | RLS policies + GUC helpers |
| 12 | `20261109140000_v04_permission_delegation` | Delegation metadata |
| 13 | `20261109150000_v04_owner_approved_delegation_allowlist` | Owner-approved allowlist (4 codes) |
| 14 | `20261109160000_v04_explicit_deny_policy` | DENY tables, triggers, rate-limit evidence |
| 15 | `20261110120000_v04_system_role_assignment_rls_lock` | SYSTEM role assignment RLS lock |

No migration is destructive and history has never been rewritten. CI asserts the exact 8-migration baseline, then applies 9→15 one at a time and verifies `_prisma_migrations` after each step (`.github/workflows/validation.yml`, `v04-pinned-replay`).

---

## 6. Test inventory

29 `*.test.mjs` files: **17 unit**, **12 integration**. One shared helper (`v04-integration-safety.mjs`) and one type file (`data-table.types.tsx`).

### 6.1 Unit suites (no database)

| File | Script | Covers |
|---|---|---|
| `architecture-boundaries.unit.test.mjs` | (not a script; run inline in CI) | Layering / import-boundary rules |
| `authorization-policy.unit.test.mjs` | `test:authorization-policy` | Pure allow/deny evaluation |
| `client-data.unit.test.mjs` | `test:client-data` | Fetch client, contracts, query keys |
| `data-table.unit.test.mjs` | `test:data-table` | Table/pagination logic |
| `organization-members-reader.unit.test.mjs` | `test:organization-members-reader` | Reader mapping |
| `organization-members-ui.unit.test.mjs` | `test:organization-members-ui` | Members view behavior |
| `organization-roles-ui.unit.test.mjs` | `test:organization-roles-ui` | Roles view behavior |
| `role-assignments-ui.unit.test.mjs` | `test:role-assignments-ui` | Assignments view behavior |
| `tenant-target-context.unit.test.mjs` | `test:tenant-target-context` | Ancestry/scope resolution |
| `v04-deny-policy.unit.test.mjs` | `test:v04-deny-policy` | DENY policy validation |
| `v04-integration-safety.unit.test.mjs` | `test:v04-integration-safety` | **New**: DB-URL and HTTP-origin guard incl. query-parameter override rejection |
| `v04-role-assignment-authorization.unit.test.mjs` | `test:v04-role-assignment` | Assignment authorization matrix |
| `v04-role-assignment-production-authorization.unit.test.mjs` | `test:v04-role-assignment-production` | Production adapter authorization |
| `v04-role-definition-owner-pre-read.unit.test.mjs` | `test:v04-role-definition-owner-pre-read` | Owner pre-read rules |
| `v04-server-boundary.unit.test.mjs` | `test:v04-server-boundary` | `server-only` + no unguarded exports |
| `v04-session-revocation.unit.test.mjs` | `test:v04-session-revocation:unit` | Lock/revalidation source contract |
| `v04-transaction-boundary.unit.test.mjs` | `test:v04-transaction-boundary` | Same-transaction authorization/operation |

### 6.2 Integration suites (require disposable PostgreSQL)

| File | Script | Requires service |
|---|---|---|
| `v03-better-auth.integration.test.mjs` | `test:v03` | PG 55432 + Next.js server |
| `v04-session-revocation.integration.test.mjs` | `test:v04-session-revocation:integration` | PG 55432 |
| `v04-session-revocation.http.integration.test.mjs` | `test:v04-session-revocation:http` | PG 55432 + Next.js |
| `v04-deny-policy.http.integration.test.mjs` | `test:v04-deny-policy:http` | PG 55432 + Next.js |
| `v04-deny-policy.integration.test.mjs` | `test:v04-deny-policy:integration` | PG 55438 |
| `v04-rls.integration.test.mjs` | `test:v04-rls` | PG 55437 + runtime role |
| `v04-application-adversarial.integration.test.mjs` | `test:v04-application-adversarial` | PG 55438 + runtime role |
| `v04-tenant-guc.integration.test.mjs` | `test:v04-tenant-guc` | PG 55435 |
| `d1-organization-slot.integration.test.mjs` | `test:d1` | PG 55436 |
| `d6-scoped-access.integration.test.mjs` | `test:d6` | PG 55433 |
| `d7-role-assignment.integration.test.mjs` | `test:d7` | PG 55435 |
| `d8-role-definition.integration.test.mjs` | `test:d8` | PG 55434 |

Every integration suite now funnels its target through `tests/v04-integration-safety.mjs`, which requires a per-suite opt-in environment variable (`=1`), parses the URL, and rejects non-loopback hosts, wrong ports, wrong databases, wrong usernames, embedded passwords, duplicate query parameters and any query parameter outside the approved allowlist (`?schema=public`). The HTTP suites additionally pin `BETTER_AUTH_URL` to exactly `http://127.0.0.1:3000` and set `redirect: "error"` on every request.

---

## 7. CI and reproducibility

`.github/workflows/validation.yml` (706 lines), triggered on `pull_request` and `workflow_dispatch`, `permissions: contents: read`, with `concurrency` cancellation.

| Job | Database | What it proves |
|---|---|---|
| `static` | none (syntactically valid URL only) | prisma validate + generate, lint, typecheck, **build**, 14 unit scripts, architecture boundaries |
| `v03-integration` | `sap_core_v03_test` :55432 (**shared by five suites**) | migrate deploy/status, Next.js boot, Better Auth readiness; V03, session-revocation SQL/HTTP, DENY HTTP and organization-provisioning HTTP |
| `v04-pinned-replay` | `sap_core_d7_test` :55435 + fresh `sap_core_d8_test` | exact 8-migration baseline, staged 9→15 upgrade with per-step assertions, full current set, D8 |
| `d1-integration` | :55436 | D1 membership slot lifecycle |
| `d6-integration` | :55433 | D6 scoped access lifecycle |
| `d7-integration` | :55435 | D7 assignments + tenant GUC |
| `d8-integration` | :55434 | D8 role definition governance |
| `v04-deny-integration` | :55438 | DENY policy SQL suite |
| `v04-application-adversarial` | :55438 + `sap_core_runtime` | non-owner runtime role, cross-tenant denials |
| `v04-rls-integration` | :55437 + `sap_core_runtime` | RLS policies under a restricted role |

Reproducibility controls: pinned pnpm and Node via `.nvmrc`, `--frozen-lockfile` everywhere, pinned `postgres:17.6` service images, disposable per-job databases on distinct host ports, and no hosted credential in any pull-request job.

**Isolation granularity:** database isolation is **per CI job, not per suite.** The `v03-integration` job runs five suites against the single `sap_core_v03_test` database, so rows written by one suite persist and are visible to the next; append-only triggers and `RESTRICT` foreign keys make most of those rows permanently undeletable. Every one of the five keeps its assertions scoped to IDs it creates, and none may mutate shared catalog rows such as the owner-approved delegation allowlist (migration 13). A suite that needs stronger isolation than that takes its own job and database, as `v04-rls-integration` and `v04-application-adversarial` do.

**CI gap:** two scripts that exist in `package.json` are never executed by the `static` job — `test:v04-integration-safety` and `test:v04-server-boundary`. See finding **A-03**.

---

## 8. Validation gate — as recorded

Per [`01-validation-execution-register.md`](01-validation-execution-register.md):

| ID | State | Note |
|---|---|---|
| V00 | PASS | Inventory only |
| V01 | PASS | Prisma multi-schema, 10 schemas |
| V02 | PASS | Cross-schema relation |
| V03 | PASS | Better Auth canonical identity |
| V04 | **BLOCKED** | Application/CI evidence strong; hosted-provider gate open |
| V05 | BLOCKED | Migration/schema integrity, drift/recovery |
| V06 | BLOCKED | Transaction/concurrency |
| V07 | BLOCKED | Pooling/session context |
| V08 | BLOCKED | Query cancellation/workload |
| V09 | BLOCKED | Error classification/recovery |
| V10 | BLOCKED | Security/privilege boundaries |

The register's **header** still cites baseline `847eff8` and its opening table predates migrations 10–15 and the current 10-job workflow. Its appended sections do record the newer evidence. Finding **A-02**.

---

## 9. What this repository is — and is not

**Is:** a working, tested authentication + multi-tenant identity + authorization + governance platform on the approved stack, with a design-system UI shell.

**Is not:** an ERP. No Master Data, Procurement, Inventory, Sales, Finance, Production, HR, System, Integration or Reporting entity, service, route, or screen exists. The nine non-`core` schemas are empty namespaces.

That distinction is the single most important input to the roadmap: the platform foundation is real, the business modules are entirely ahead.

---

## 10. Result

- Repository inventory: **PASS** at `862eb00`.
- Stack, schemas, migrations, routes, tests and CI: **documented above and verified by source inspection**.
- Runtime execution during this audit: **none**. No test, build, migration, SQL, Docker or database operation was performed.
- Validation gate: unchanged by this document. V04–V10 remain **BLOCKED**; Phase 1 remains **NOT READY**.
- Detailed feature status: [implementation-status-matrix.md](implementation-status-matrix.md).
- Forward plan: [master-implementation-roadmap.md](master-implementation-roadmap.md).
- Defects and risks: [audit-findings.md](audit-findings.md).
