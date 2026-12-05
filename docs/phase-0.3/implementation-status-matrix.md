# Phase 0.3 — Implementation Status Matrix

**Assessment date:** 2026-11-11
**Repository:** `fandyajpo/sap_core`, branch `feat/ui-quality-gate`, HEAD `862eb00`
**Method:** source inspection only. No test, build, migration, SQL, Docker command or database connection was executed.

---

## 1. Status vocabulary

Six dimensions are assessed **separately** for every feature: Database/schema, Backend/domain service, API, Frontend/UI, Automated tests, Runtime/technical validation.

| Status | Meaning |
|---|---|
| `IMPLEMENTED` | Evidence confirms the acceptance criteria for that dimension. |
| `PARTIAL` | An artifact exists but is incomplete for the dimension. |
| `MISSING` | No implementation found for that dimension. |
| `NOT TESTED` | Implementation exists but verification evidence is unavailable. |
| `BLOCKED` | Cannot be verified because a prerequisite is missing. |

Two rules govern this matrix:

1. **Existence is not implementation.** A model, route, component or test file is never sufficient on its own; the row states what the artifact actually does.
2. `MISSING` at a dimension that is structurally **not applicable** (e.g. Frontend for a database-only RLS control) means "no artifact exists", not "there is a defect". Such cells are marked `MISSING (n/a)`.

`Runtime` states reflect **recorded** CI/register evidence, not execution performed during this audit. No runtime state here is a claim that something was run today.

---

## 2. Core — identity and authentication

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-01 | Better Auth identity persistence (`user`, `session`, `account`, `verification`) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `schema.prisma` 78–151; `src/lib/auth.ts`; `src/app/api/auth/[...all]/route.ts`; `src/app/sign-in/page.tsx`, `register/page.tsx`, `account/page.tsx`; `tests/v03-better-auth.integration.test.mjs` (1,192 lines); CI `v03-integration` | Email/password only. No OAuth/social provider, email verification, password reset or MFA is configured. |
| C-02 | Canonical ERP identity as `core.user` (no second login identity) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `User` model; `prismaAdapter(prisma)`; X06 RESTRICT migration 6; V03 replay evidence | — |
| C-03 | Hard user deletion prevented | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | MISSING | IMPLEMENTED | IMPLEMENTED | `user.deleteUser.enabled: false` in `auth.ts`; `onDelete: Restrict` on Session/Account; V03 suite | No admin-facing user lifecycle exists at all. |
| C-04 | Server-derived actor identity (never client-supplied) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `getCurrentSession()`; `requireTenantPermission`; `role-assignments/route.ts` rejects `actorUserId`; adversarial HTTP tests | — |

---

## 3. Core — organization, company, plant

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-05 | Organization / Company / Plant entities and hierarchy | IMPLEMENTED | IMPLEMENTED | PARTIAL | PARTIAL | IMPLEMENTED | IMPLEMENTED | Models 153–196; composite unique targets; migration 7; `d6`/`v03` suites | **No provisioning**: nothing creates an Organization, Company or Plant. |
| C-06 | Provisioning: create/update/delete Organization, Company, Plant | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | Exhaustive search for `prisma.organization.create` / `company.create` / `plant.create` returns zero matches; readiness audit §4 confirms absence | Bootstrap of a new tenant is impossible through the application. Fixtures must be inserted by tests. |
| C-07 | Company read (tenant-scoped) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | PARTIAL | IMPLEMENTED | IMPLEMENTED | `src/lib/tenant-resource-reader.ts` `getCompany`; `companies/[companyId]/route.ts`; `v03` sibling-scope tests | UI has no Company detail screen; only client-data helpers. |
| C-08 | Plant read (tenant-scoped) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | PARTIAL | IMPLEMENTED | IMPLEMENTED | `getPlant`; `plants/[plantId]/route.ts`; `v03` suite | No Plant UI. |
| C-09 | Organization membership lifecycle (invite → active → suspend → revoke/end) | IMPLEMENTED | MISSING | MISSING | MISSING | IMPLEMENTED | IMPLEMENTED | `organization_membership_user_slot_key`; `tests/d1-organization-slot.integration.test.mjs` | **No service and no endpoint.** Only the DB slot rule is enforced and tested. |
| C-10 | Organization member listing | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `organization-members-reader.ts`; `members/route.ts`; `organization-members-view.tsx`; `organization-members-ui` test | Read-only; no invite/manage affordance (correctly, since no endpoint exists). |

---

## 4. Core — scoped access

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-11 | CompanyMembership lifecycle | IMPLEMENTED | IMPLEMENTED | MISSING | MISSING | IMPLEMENTED | IMPLEMENTED | `scoped-access-service.ts` (600 lines) create/suspend/restore/revoke/end with transactional parent checks; `d6` suite (669 lines) | Not exposed over HTTP; no UI. |
| C-12 | PlantAssignment lifecycle | IMPLEMENTED | IMPLEMENTED | MISSING | MISSING | IMPLEMENTED | IMPLEMENTED | Same service; `plant_assignment_user_plant_current_key`; `d6` suite | Not exposed over HTTP; no UI. |
| C-13 | Session-bound persistence adapter (no unbound façade) | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `scoped-access.ts` exports only `createSessionBoundScopedAccessDatabase`; `v04-server-boundary` + `v04-session-revocation:unit` assert it | — |
| C-14 | Scoped access over HTTP | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | No route under `src/app/api` calls the scoped-access service | Largest functional gap in the Core module. |

---

## 5. Core — authorization and governance

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-15 | Permission catalog | IMPLEMENTED | IMPLEMENTED | PARTIAL | PARTIAL | IMPLEMENTED | IMPLEMENTED | `PermissionDefinition`; 15 codes asserted by `v04-rls`; `authorization-policy-core.ts` | No catalog endpoint; surfaces only through role screens. |
| C-16 | Delegation allowlist (owner-approved) | IMPLEMENTED | IMPLEMENTED | PARTIAL | PARTIAL | IMPLEMENTED | IMPLEMENTED | `PermissionDelegationPolicy`; migrations 12–13; CI asserts exactly `company.read`, `organization.read`, `plant.read`, `roles.read` delegable | No governance screen for the allowlist (by design, owner-controlled). |
| C-17 | System role definitions (8 built-in roles) | IMPLEMENTED | IMPLEMENTED | PARTIAL | PARTIAL | IMPLEMENTED | IMPLEMENTED | `builtInRoles` set (8) in `authorization-grant-loader.ts`; partial unique `(scope, code)` | — |
| C-18 | Custom role creation and revision | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `role-definition-service.ts` (451), `tenant-role-definition-service.ts` (283), `roles/route.ts`, `revisions/route.ts`, `organization-roles-view.tsx`, `d8` (941 lines) | Revision endpoint has malformed-body coverage but no full success/denial/stale-version matrix. |
| C-19 | Sealed permission snapshots | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | PARTIAL | IMPLEMENTED | IMPLEMENTED | `permissions_locked_at`; grants rejected after sealing; `d8` suite | — |
| C-20 | Typed role assignments (Organization/Company/Plant) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | Migration 8; `role-assignment-service.ts` (410); `assignments/route.ts`; `role-assignments-view.tsx` (447); `d7` (514) | — |
| C-21 | Assignment authorization (scope/actor/spoof rejection) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `role-assignment-authorization-core.ts` (537); `v04-role-assignment*` unit suites; HTTP spoofing tests | — |
| C-22 | Explicit DENY policies | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | MISSING | IMPLEMENTED | IMPLEMENTED | `tenant-deny-policy-service.ts` (513); migration 14; 3 routes; `v04-deny-policy` unit + integration + HTTP | **No UI.** Client API layer and React Query hooks exist but no component imports them (finding A-08). |
| C-23 | DENY precedence at exact scope only (no cascade) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `authorization-policy-core.ts`; exact `IS NOT DISTINCT FROM` scope match in grant loader; `v04-rls` scope assertions | — |
| C-24 | DENY audit evidence + rate limiting | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | MISSING | IMPLEMENTED | IMPLEMENTED | `TenantDenyAuditEvent`; append-only triggers (SQLSTATE 55000); 10/actor and 50/Organization per 5 minutes; HTTP test asserts 10-event cap | No audit viewer UI. |
| C-25 | Break-glass access | PARTIAL | MISSING | MISSING | MISSING | PARTIAL | NOT TESTED | `is_break_glass`, `break_glass_reason`, `BreakGlassAccessAudit` exist; grant loader filters `is_break_glass = FALSE`; service rejects break-glass | Declared in schema, unreachable in product. No activation path, no review workflow. |
| C-26 | Audit evidence (general) | PARTIAL | PARTIAL | PARTIAL | MISSING | PARTIAL | PARTIAL | 3 audit tables only: `role_definition_audit`, `break_glass_access_audit`, `tenant_deny_audit_event`; DENY history endpoint | No general `system.audit_event`; no cross-module audit trail. |

---

## 6. Core — session, tenant isolation, RLS

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-27 | Session revocation linearization (`FOR SHARE` on exact session row) | IMPLEMENTED | IMPLEMENTED | PARTIAL | PARTIAL | IMPLEMENTED | IMPLEMENTED | `verified-session-lock.ts`; `tenant-authorization.ts` step order; `v04-session-revocation.*` (unit + SQL + HTTP); PR #62 evidence | No session administration endpoints (list/revoke others); only Better Auth sign-out. |
| C-28 | Tenant context via transaction-local GUCs | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `set_config(..., true)` calls in `tenant-authorization.ts`; `v04-tenant-guc` suite | — |
| C-29 | Tenant target ancestry resolution (Organization→Company→Plant) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `tenant-target-context.ts` / `-core.ts`; `tenant-target-context.unit.test.mjs`; HTTP sibling-scope tests | — |
| C-30 | Row-Level Security policies | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | BLOCKED | Migration 11 (341 lines), 13 RLS tables asserted by `v04-rls`; dedicated suite under a non-owner `sap_core_runtime` role | **Hosted Prisma Postgres credential is a superuser.** RLS is defense-in-depth only and cannot be claimed as a production boundary. |
| C-31 | Restricted runtime role contract | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | BLOCKED | `docs/phase-0.3/v04-rls-runtime-role-contract.md`; `v04-rls` + `v04-application-adversarial` create `sap_core_runtime` in disposable DBs | Role exists only in test databases, never in hosted production. |

---

## 7. Core — frontend and client data

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| C-32 | Client data layer (fetch client, contracts, query keys, hooks) | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `src/lib/client-data/` (11 files); `client-data.unit.test.mjs` (346) | DENY hooks unused (A-08). |
| C-33 | Reusable data table (sort/paginate) | MISSING (n/a) | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `src/components/data-table/` (4 files); `data-table.unit.test.mjs` | — |
| C-34 | Design tokens, themes, motion | MISSING (n/a) | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | PARTIAL | IMPLEMENTED | `tokens.css` (111), `themes.css` (139), `motion.css` (46), `globals.css` (406); UI showcase | No automated visual/token regression test. |
| C-35 | Organization navigation shell | MISSING (n/a) | MISSING (n/a) | MISSING (n/a) | PARTIAL | PARTIAL | IMPLEMENTED | 3 pages under `organizations/[organizationId]/`; header nav links Home/Account only | No organization switcher, no Company/Plant navigation, no route from landing page to tenant pages. |

---

## 8. Platform and engineering foundation

| # | Feature | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| P-01 | Multi-schema Prisma foundation (10 schemas) | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `datasource.schemas`; migrations 2/5; V01 PASS | Only `core` has models. |
| P-02 | Forward-only migration system | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | 16 migrations; `v04-pinned-replay` asserts per-step history | No drift-detection job. A schema↔migrations diff gate was tested and is **blocked**: the diff is already non-empty on a clean checkout, because the schema does not declare migration 14's tenant_deny_policy composite FKs and uses Prisma's default constraint names — see the [V04.8 finding](v04.8-schema-migration-drift-finding-2026-11-13.md). |
| P-03 | Disposable-database test safety guards | MISSING (n/a) | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `tests/v04-integration-safety.mjs` (138); unit suite (85); `redirect: "error"` in both HTTP suites; `static` job in `validation.yml` | Guard unit test now runs in the `static` CI job (R01-08). |
| P-04 | Server-only boundary enforcement | MISSING (n/a) | IMPLEMENTED | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | IMPLEMENTED | `server-only` imports across privileged modules; `v04-server-boundary.unit.test.mjs`; `static` job in `validation.yml` | Server-only boundary suite now runs in the `static` CI job (R01-08). |
| P-05 | Architecture boundary tests | MISSING (n/a) | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `tests/architecture-boundaries.unit.test.mjs` (598), run inline in `static` | — |
| P-06 | CI with 10 jobs and pinned toolchain | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | IMPLEMENTED | IMPLEMENTED | `validation.yml`; `.nvmrc`; `--frozen-lockfile`; `postgres:17.6` | No hosted/deployment verification. |
| P-07 | Local development infrastructure | IMPLEMENTED | IMPLEMENTED | MISSING (n/a) | MISSING (n/a) | MISSING | IMPLEMENTED | `docker-compose.yml` (PG 17.6 on 5433); `.env.example` | Dev DB is explicitly *not* a valid test target; runbook forbids it. |

---

## 9. ERP business modules

All nine business schemas exist as **empty namespaces**. No model, table, service, route, component or test exists for any of them. A repository-wide search of `src` for `master_data|procurement|inventory|finance|human_resources` returns zero matches.

| # | Module | DB | Backend | API | Frontend | Tests | Runtime | Evidence | Outstanding gap |
|---|---|---|---|---|---|---|---|---|---|
| M-01 | Master Data (business partners, materials, units) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `master_data` namespace only; single technical `ValidationReference` model, not a business entity | Entire module. |
| M-02 | Procurement (requisition, PO, receipt, vendor invoice) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `procurement` namespace only (migration 5) | Entire module; policies unresolved in Phase 0. |
| M-03 | Inventory (locations, movements, balances, transfers) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `inventory` namespace only | Entire module; stock dimensions/policy unresolved. |
| M-04 | Sales (quotation, order, delivery, billing) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `sales` namespace only | Entire module; price/tax/currency rules unresolved. |
| M-05 | Finance (CoA, journals, AP/AR, accounting effects) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `finance` namespace only | Entire module. P06 closes ownership but not physical model or accounting policy. |
| M-06 | Production (BOM, work centers, orders, confirmations) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `production` namespace only | Entire module; costing/scheduling unresolved. |
| M-07 | Human Resources (employee, department, position) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `human_resources` namespace only | Entire module; employee-vs-login identity unresolved. |
| M-08 | System platform (settings, audit, numbering, document types) | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `system` namespace only | Entire module; no `system.audit_event` despite audit being cross-cutting. |
| M-09 | Integration | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | `integration` namespace only | Reserved by decision; must stay empty until an ADR approves it. |
| M-10 | Reporting and analytics | MISSING | MISSING | MISSING | MISSING | MISSING | MISSING | No reporting module, no read models beyond the two tenant readers | Entire capability. |

---

## 10. Coverage summary

Counting the rows above (Core 35, Platform 7, ERP 10 = 52 features × 6 dimensions = 312 cells):

| Dimension | IMPLEMENTED | PARTIAL | MISSING | NOT TESTED | BLOCKED |
|---|---|---|---|---|---|
| Database/schema | 31 | 2 | 19 | 0 | 0 |
| Backend/domain | 31 | 1 | 20 | 0 | 0 |
| API | 17 | 6 | 29 | 0 | 0 |
| Frontend/UI | 13 | 9 | 30 | 0 | 0 |
| Automated tests | 35 | 4 | 13 | 0 | 0 |
| Runtime validation | 36 | 1 | 12 | 1 | 2 |

Reading the shape:

- **Database and backend are the strong layers** (31 of 52 each). Almost half the `MISSING` cells in those two rows come from the ten ERP features alone.
- **The API is the narrowest implemented layer** (17). Eight organization-scoped route handlers exist (plus the Better Auth catch-all); there is no mutation surface for Organization, Company, Plant, membership or scoped access.
- **Frontend has the most `MISSING` cells** (30) and the most `PARTIAL` (9): pages exist for three tenant slices, but there is no provisioning, DENY, Company/Plant detail or tenant navigation.
- **Tests outperform the features they cover** (35 implemented). Suites exist for services that have no HTTP surface — which is precisely the gap behind findings A-07 and A-16.
- **Runtime has exactly two `BLOCKED` cells** — RLS and the restricted runtime role — blocked by the hosted-provider privilege limitation (A-05), not by missing code. The single `NOT TESTED` cell is break-glass, whose implementation does not exist to test.

### Features with a complete vertical slice (no dimension MISSING)

C-01, C-02, C-04, C-10, C-15, C-16, C-17, C-18, C-19, C-20, C-21, C-27, C-28, C-29 — fourteen features, all in identity, tenancy reads, authorization governance, session/tenant context.

Note that C-15, C-16, C-17, C-19 and C-27 are complete at `PARTIAL` in some dimensions; they have no missing layer, but the layer they do have is not yet sufficient for production use (for example, the permission catalog has no dedicated endpoint).

### Features with an API but no screen

C-22 (DENY policies) and C-24 (DENY audit/rate limiting): the routes and services are implemented and tested, and the client hooks exist, but no component consumes them (A-08).

### Features blocked from any vertical slice

C-06 (provisioning), C-09 (Organization membership lifecycle), C-14 (scoped access over HTTP), C-25 (break-glass), and all of M-01…M-10.

---

## 11. Notes on evidence quality

- `IMPLEMENTED` for tests means the suite exists and CI is configured to run it. Test *results* quoted elsewhere come from the [execution register](01-validation-execution-register.md) and are recorded evidence, not re-executed here.
- `IMPLEMENTED` for runtime means a CI job exercises that path against a disposable PostgreSQL instance. It never means hosted or production behavior.
- The `v04-deny-policy.integration` suite and the two runtime-role suites create their own fixtures and, for append-only DENY tables, rely on strict disposable-database isolation rather than row cleanup. That is a documented safety boundary, not complete teardown.
