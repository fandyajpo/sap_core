# Phase 0.3 — Audit Findings

**Assessment date:** 2026-11-11
**Repository:** `fandyajpo/sap_core`, branch `feat/ui-quality-gate`, HEAD `862eb00`
**Method:** source inspection only. No test, build, migration, SQL, Docker command or database connection was executed.

Severity reflects **impact on the next implementation steps and on production safety**, not on code style.

---

## 1. Summary

| ID | Severity | Area | Finding | Disposition |
|---|---|---|---|---|
| A-01 | High | Authorization | CASL is mandated by Phase 0 but is not installed; authorization is a bespoke policy core | Decision required (adopt or amend ADR) |
| A-02 | Medium | Documentation | Validation execution register header, baseline commit and gate table are stale | Partially remediated here; register itself untouched |
| A-03 | Medium | CI | Two existing `test:*` scripts are never executed by CI | One-line fix |
| A-04 | Medium | Documentation | Baseline assessment described an empty repository | **Fixed** in this audit |
| A-05 | Critical | Security/production | Hosted Prisma Postgres credential is a superuser; RLS cannot be a production boundary | Owner acceptance required |
| A-06 | High | Core | No Organization/Company/Plant provisioning exists; a tenant cannot be created | Roadmap R02-01…R02-03 |
| A-07 | High | Core | Membership and scoped-access lifecycles exist as tested services with no HTTP surface | Roadmap R02-04/R02-05 |
| A-08 | Low | Frontend | DENY client hooks are written but no component consumes them | Roadmap R03-05 |
| A-09 | Medium | Authorization | Break-glass is declared in schema and explicitly rejected in code; no activation path | Roadmap R03-02 |
| A-10 | High | Audit/System | No general audit store; only three narrow audit tables; `system` schema empty | Roadmap R03-06/R11-02 |
| A-11 | Medium | Documentation | Nine ERP schemas exist as empty namespaces and can be mistaken for implementation | Documented in matrix |
| A-12 | Medium | Session governance | No session administration endpoints; only sign-out | Roadmap R03-03 |
| A-13 | High | Data integrity | Idempotency exists only for DENY creation and role revisions; no general mechanism | Requires design before ERP |
| A-14 | Low | Repository hygiene | `docs/research/` is untracked; root README is one line | Owner choice |
| A-15 | Low | Packaging | `ui-showcase` demo route ships in the production route tree | Owner choice |
| A-16 | Medium | Latent risk | Lifecycle service methods perform no authentication or authorization themselves | Must not be wired naively |
| A-17 | Medium | Migrations | No drift-detection job; V05 remains unevidenced | Roadmap R01-02 |
| A-18 | Low | Configuration | Dev credentials committed in `docker-compose.yml` and `.env.example` | Acceptable for dev; keep out of prod |

---

## 2. Details

### A-01 — CASL is mandated but absent — **High**

**Evidence.** Phase 0 accepts CASL as the application permission engine: `docs/phase-0/01-technology-stack.md` ("Better Auth / CASL"), `docs/phase-0/06-authorization-specification.md` ("CASL is the accepted application permission-modeling library"), ADR-004 in `docs/phase-0/20-architecture-decisions.md`, and P09 closure (`p09-technology-stack-decision-closure.md`, `p09-decision-matrix.md` P09.5). P06 and P10 both restate that CASL remains separate from authentication.

The implementation instead ships `src/lib/authorization-policy-core.ts` (233 lines) — a hand-written decision function over role grants and explicit DENY sets — plus `authorization-grant-loader.ts` (370). `package.json` contains **no `@casl/*` dependency**, and a repository-wide search finds CASL only in documentation.

**Impact.** Architecture documents and code disagree. Any future contributor reading P04 will expect CASL abilities; the actual contract is a custom `evaluateAuthorization({ permission, target, grants, denies })`. This is not a security defect — the implemented model is deny-by-default, scope-exact and tested — but it is a governance defect that will cause incorrect assumptions about query filtering, ability serialization and rule composition.

**Remediation (choose one, record it):**

1. **Adopt CASL.** Pin a version, express the existing role/permission catalog as abilities with conditions, and prove equivalence: every decision produced by `evaluateAuthorization` in the current unit suite must reproduce under CASL. Only then replace the core.
2. **Amend the ADR.** Record that SAP Core uses a purpose-built policy core because the permission model is grant/DENY-table-driven rather than ability-driven, and update `06-authorization-specification.md`, P04/P06/P10 references and the skills knowledge base in the same change.

Do not leave the current state undocumented. Everything else in this list is smaller than this decision.

---

### A-02 — Validation register is stale — **Medium**

**Evidence.** `docs/phase-0.3/01-validation-execution-register.md`:

- Header: "Baseline commit inspected: `847eff88d82967d931afed7335254d605b46cdad`" — a commit from the empty-repository era.
- The gate table's V04 row cites PR #64 and run `#42597914590` while later appended sections cite PR #72, PR #80, PR #82 and ten-job runs.
- V01/V02/V03 rows describe six to nine migrations; the repository now has **15**.
- The register states V04 remains BLOCKED — which is still correct — but its evidence pointers are internally inconsistent across sections.

**Impact.** The single document that decides whether Phase 1 may start cannot be read top-to-bottom; a reviewer must reconstruct state from appended sections. That is exactly the failure mode the audit is meant to prevent.

**Remediation.** Rewrite the gate table so each row carries its latest evidence and the current HEAD; move superseded sections under a clearly labelled "historical" heading; add a "last reconciled at commit" line. This audit does not modify the register (out of scope for the four deliverables); roadmap item **R01-09** covers it.

---

### A-03 — Two test scripts are never run by CI — **Medium**

**Evidence.** `.github/workflows/validation.yml`, `static` job steps (lines 41–55) run:

`test:tenant-target-context`, `test:authorization-policy`, `test:organization-members-reader`, `test:v04-transaction-boundary`, `test:v04-session-revocation:unit`, `test:v04-role-assignment`, `test:v04-role-assignment-production`, `test:v04-role-definition-owner-pre-read`, `test:v04-deny-policy`, `test:client-data`, `test:data-table`, `test:organization-members-ui`, `test:organization-roles-ui`, `test:role-assignments-ui`, and `node --test tests/architecture-boundaries.unit.test.mjs`.

`package.json` also defines `test:v04-integration-safety` (added with the guard unit suite) and `test:v04-server-boundary`. **Neither is invoked.**

**Impact.** The guard that protects every disposable-database suite — including the new rejection of `pg-connection-string` host/port/db/user/password query overrides — has no CI enforcement. A regression that silently re-permits a remote target would pass CI. Same for the `server-only` boundary assertion.

**Remediation.** Add to the `static` job:

```yaml
- run: pnpm test:v04-integration-safety
- run: pnpm test:v04-server-boundary
```

Better: replace the enumerated list with a generated run of every `test:*` script, so a new suite cannot be born unverified.

---

### A-04 — Baseline assessment described an empty repository — **Medium**, **FIXED**

**Evidence.** The 2026-11-06 `00-repository-baseline-assessment.md` recorded 65 documentation entries, no `package.json`, no `src/`, no schema, no migrations, no tests, no CI — accurate then, wrong now.

**Remediation.** Rewritten in this audit against HEAD `862eb00`, with an explicit supersession notice so the historical record is not silently rewritten.

---

### A-05 — Hosted credential is a superuser; RLS is not a production boundary — **Critical**

**Evidence.** `docs/phase-0.3/v04-foundation-readiness-audit-2026-11-10.md` §6 and `docs/operations/production-database-roles.md`: the hosted Prisma Postgres credential was observed as superuser/effectively full-access, tables are owned by it, and the provider does not offer custom roles or per-table privilege separation. `DATABASE_URL` and `MIGRATION_DATABASE_URL` differ for secret-lifecycle reasons only.

The RLS implementation (migration 11, 341 lines) and its test suite are genuine and passing under a restricted `sap_core_runtime` role. That role exists **only in disposable test databases**.

**Impact.** Anyone reading "tenant RLS" may believe a database-level guarantee exists in production. It does not. Application-layer authorization is the only real boundary on the hosted provider, and any actor who can execute arbitrary SQL with the hosted credential bypasses tenant isolation entirely.

**Remediation.** Roadmap **R13-01**: either (a) move to a provider that supports a non-superuser runtime role driven by pool-scoped GUCs, or (b) obtain explicit written owner acceptance of the residual risk, and make every document state that RLS is defense-in-depth on CI only. Also considered, not yet decided: a scoped-JWT connection pattern (see `v04-prisma-postgres-hosted-preflight.md`), which has not been validated against the current Prisma adapter.

---

### A-06 — No tenant provisioning — **High**

**Evidence.** `src/app/api` exposes only reads for Company and Plant and a member list. There is no `POST /api/organizations`, no Company or Plant mutation. Searches for `prisma.organization.create`, `company.create`, `plant.create` and `organizationMembership.create` across `src` return **zero matches**. The readiness audit §4 lists "Organization creation or deletion", "Company or Plant create/update/delete" and "membership invitation" as deliberately out of scope.

**Impact.** Every integration test seeds tenants with raw SQL. A real customer cannot be onboarded, so no ERP module can be exercised end to end even once R04 starts.

**Remediation.** Roadmap R02-01…R02-03 and R02-07. The creator-membership must be created in the same transaction as the Organization, otherwise a newly created tenant has no owner.

---

### A-07 — Membership and scoped-access lifecycles have no HTTP surface — **High**

**Evidence.** `src/lib/scoped-access-service.ts` (600 lines) implements create/suspend/restore/revoke/end for CompanyMembership and PlantAssignment with transactional parent checks, and is covered by `tests/d6-scoped-access.integration.test.mjs` (669 lines). `createScopedAccessService` is imported **only** by that test. No route handler references it. Organization membership has only a read path (`organization-members-reader.ts`); the lifecycle is enforced at DB level and tested by `d1` (292 lines), with no service.

**Impact.** The tests prove a capability the product cannot use. Wiring it naively would be worse: the service methods do **not** authenticate or authorize an actor (A-16).

**Remediation.** Roadmap R02-04/R02-05: wrap the existing service behind `createSessionBoundScopedAccessDatabase` plus `requireTenantPermission` with explicit permissions (`company.members.manage`, `plant.assignments.manage`), and reuse the `d6` scenarios as HTTP contract tests.

---

### A-08 — DENY client layer is unused — **Low**

**Evidence.** `src/lib/client-data/api/deny-policies.ts` (40 lines), `queries/use-deny-policies.ts` (66 lines, three hooks) and `contracts.ts` types exist. A search for `useTenantDenyPolicyHistory`, `useCreateTenantDenyPolicy` and `useRevokeTenantDenyPolicy` finds matches **only inside the hook file itself**; no component imports them. The three currently wired components import members, roles and role-assignment hooks only.

**Impact.** Dead code, not a security risk. It also means the DENY feature — the most sophisticated authorization control in the product — has no user interface, so it can only be exercised by tests.

**Remediation.** Roadmap R03-05: build the DENY history/create/revoke screens, or delete the hooks. Half-implemented client code accumulates drift.

---

### A-09 — Break-glass is declared and rejected, but unreachable — **Medium**

**Evidence.** `OrganizationRoleAssignment`, `CompanyRoleAssignment` and `PlantRoleAssignment` carry `isBreakGlass` and `breakGlassReason`; `BreakGlassAccessAudit` exists as a table. The grant loader filters `ra."is_break_glass" = FALSE` in every branch, and the HTTP route rejects caller-supplied break-glass fields. No service activates break-glass, and the request path explicitly cannot.

**Impact.** The schema and the audit documentation imply a controlled emergency-access capability. In reality, no one can use it, and the filtering makes it a permanent deny. That is safe but misleading; the audit table is never written.

**Remediation.** Roadmap R03-02: implement activation with mandatory reason, bounded duration, and separate review; decide whether self-approval is permitted (SoD, R03-08). If it stays unimplemented, remove it from documentation claims rather than leaving a phantom capability.

---

### A-10 — No general audit store — **High for Finance/HR**

**Evidence.** Only three audit tables exist: `role_definition_audit`, `break_glass_access_audit`, `tenant_deny_audit_event`. The `system` schema — designated owner of cross-cutting audit evidence in `docs/phase-0/04-module-ownership.md` — contains **no models at all**.

**Impact.** Core authorizations are auditable in narrow slices only. Finance posting, HR data access and administrative changes would have no evidence trail unless each module invents its own table, which contradicts the ownership model.

**Remediation.** Roadmap R03-06/R11-02: define `system.audit_event` with actor, tenant, action, target, outcome, request correlation and append-only enforcement; wire Core mutations first; require it for Finance and HR before those modules start.

---

### A-11 — Nine ERP schemas are empty namespaces — **Medium (documentation risk)**

**Evidence.** Migration 5 creates `master_data`, `procurement`, `inventory`, `sales`, `finance`, `production`, `human_resources`, `integration`, `system`. Only `master_data` has a model (`ValidationReference`, a technical proof of concept, not a business entity). A search of `src` for `master_data|procurement|inventory|finance|human_resources` returns zero matches.

**Impact.** V01 legitimately passes "ten schemas exist". A careless reading turns that into "ten modules exist". The distinction between a namespace and a module must be explicit in every status document — which the [status matrix](implementation-status-matrix.md) now does.

**Remediation.** No code change. Keep the vocabulary strict: schema ≠ module ≠ implementation. Do not create tables until each module's policies are approved.

---

### A-12 — No session administration — **Medium**

**Evidence.** Sessions are created and deleted by Better Auth through `/api/auth/[...all]`; `sign-out-button.tsx` calls it. `lockVerifiedSessionRow` provides revocation linearization. There is no endpoint to list a user's sessions or revoke one belonging to someone else; `user.deleteUser.enabled: false`.

**Impact.** The most common security operation — "sign this user out everywhere" — cannot be performed. P10 session governance is implemented at the transaction level but not as a product capability.

**Remediation.** Roadmap R03-03, reusing the existing lock semantics so revocation ordering stays correct.

---

### A-13 — Idempotency is narrow — **High before ERP**

**Evidence.** DENY creation is protected by a unique policy identity and returns 409 on duplicate (`v04-deny-policy.http` asserts `[201, 409]` under concurrency). Role revisions use versions. Nothing else is idempotent: there is no request key, no operation ledger, no replay store.

**Impact.** Phase 0 requires idempotent retry for receipts, postings, transfers and confirmations (`16-business-transaction-flows.md`, "shared safeguards"). Every ERP module needs this, and building it ad hoc five times will produce five semantics.

**Remediation.** Design a single operation-identity mechanism before the first ERP write path (roadmap R06-02/R08-04), and require it in the roadmap's acceptance criteria. Prefer a table-backed operation key per module aggregate over inventing behaviour per endpoint.

---

### A-14 — Repository hygiene — **Low**

**Evidence.** `docs/research/` is untracked in the working tree. Root `README.md` is one line (`# sap_core`).

**Impact.** None functional. The untracked folder is invisible to review; the README gives no orientation to a new contributor.

**Remediation.** Owner decision: commit, gitignore, or remove `docs/research/`. Expand the README to point at the baseline assessment and roadmap. This audit does not touch `docs/research/` and does not stage anything.

---

### A-15 — Showcase route ships in the production tree — **Low**

**Evidence.** `src/app/ui-showcase/page.tsx` (14 lines) plus `src/components/ui-showcase/` (5 files, including `simulations.ts`) are routable at `/ui-showcase` in any deployment.

**Impact.** Cosmetic and mildly confusing for production users; not a security issue (the page is authenticated and uses simulated data). It does, however, mean the component gallery is part of the shipped surface.

**Remediation.** Owner choice: keep as an internal design reference, move behind an environment flag, or remove.

---

### A-16 — Lifecycle services are authorization-blind by design — **Medium (latent)**

**Evidence.** The 2026-11-09 source audit records: `scoped-access-service.ts` "validates parent relationships and status transitions; its service methods do not independently authenticate an actor or authorize a permission." The current tree confirms this; the service's exported surface takes plain IDs.

**Impact.** Correct today, because nothing routes to it. Dangerous tomorrow: any future route or server action that calls it directly would create a fully unauthenticated tenant mutation path.

**Remediation.** When exposing it (R02-05), never call the core service from a route. Call the session-bound adapter, which locks the session and supplies the actor, and perform `requireTenantPermission` in the same transaction. Add an architecture-boundary test asserting no route imports `createScopedAccessService` directly.

---

### A-17 — No migration drift detection — **Medium**

**Evidence.** `v04-pinned-replay` proves replays and staged upgrades, which is strong. There is no job comparing the checked-in schema against a database migrated to HEAD, and V05 remains BLOCKED.

**Impact.** A schema edited without a migration would deploy cleanly and fail at runtime.

**Remediation.** Roadmap R01-02: add a job running `prisma migrate diff --from-migrations --to-schema-datamodel --exit-code` (or equivalent) on the disposable database.

---

### A-18 — Dev credentials in configuration files — **Low**

**Evidence.** `docker-compose.yml` sets `POSTGRES_PASSWORD: sap_core_dev`; `.env.example` contains the matching local URL. Comments in both state this is local development only, and `.gitignore` excludes `.env`.

**Impact.** Acceptable as-is; the risk is accidental reuse. Test suites are guarded against the dev target by port/name validation, and the isolated-environment runbook forbids it as a test target.

**Remediation.** None required. Keep `.env.example` clearly non-production and never add a real credential to either file.

---

## 3. Outdated documentation inventory

| Document | Problem | Action |
|---|---|---|
| `docs/phase-0.3/00-repository-baseline-assessment.md` | Described an empty repository | **Rewritten (this audit)** |
| `docs/phase-0.3/01-validation-execution-register.md` | Stale baseline `847eff8`, stale gate table, internally inconsistent evidence sections | Roadmap R01-09 |
| `docs/phase-0.3/02-validation-harness-bootstrap.md` | Written for the harness bootstrap; still lists CASL and RLS as "later stages" | Revise when A-01 is decided |
| `docs/phase-0.3/v04-tenant-isolation-audit.md`, `v04-tenant-scope-consolidated-review.md` | Record "no provisioning flow" — still true, but they also predate migrations 10–15 | Annotate as historical; matrix supersedes status |
| `docs/phase-0.3/v04-application-layer-source-audit-2026-11-09.md` | F-01…F-05 are open in its text, closed in reality | Already superseded by the reconciliation doc; keep as historical |
| Root `README.md` | One line | Expand (A-14) |

---

## 4. Missing technical evidence (V04–V10)

| Validation | What is missing | Where it blocks |
|---|---|---|
| V04 | Hosted identity/privilege verification, hosted migration state, owner acceptance of the provider limitation | Production; also invalidates any RLS-based claim |
| V05 | Drift detection, recovery rehearsal | Safe schema evolution |
| V06 | Deterministic concurrency schedules for financial/stock invariants | All of R05–R09 |
| V07 | Pool-reuse isolation proof for session and tenant GUC lifetime | PgBouncer/pooled deployment |
| V08 | Statement timeout, cancellation, bounded workload | Operational safety |
| V09 | Error taxonomy, redaction, retry classification | Client error handling, support |
| V10 | Least-privilege verification against the documented role matrix | Production security sign-off |

Each is a roadmap item in R01. None of them can be cleared by reading code — they need execution on a disposable target, which this audit deliberately did not perform.

---

## 5. Residual risk register

| Risk | Owner acceptance needed |
|---|---|
| Hosted DB credential is effectively unrestricted; RLS does not protect against arbitrary SQL | **Yes** — A-05 |
| Authorization is application-only; any server-side path that forgets `requireTenantPermission` is unprotected | Yes — mitigated by boundary tests and route review |
| Break-glass declared but unusable | Decide implement or remove — A-09 |
| Append-only DENY tables mean a DENY test database can never be cleaned; isolation is the only safety | Accepted in suite documentation |
| Dev database on port 5433 with a known password | Accepted for local only |
| `docs/research/` untracked | Owner choice |

---

## 6. Blocking owner decisions (not defects)

These are not implementation gaps; they are decisions without which a module cannot be designed honestly. All are recorded as unresolved in Phase 0 and **must not be invented**:

1. **CASL adoption or ADR amendment** (A-01).
2. **Fiscal calendar and accounting policy** — fiscal-year ownership, period rules, currency and tax (`09-entity-catalog.md`, P06 backlog).
3. **Procurement policy** — tolerances, over-receipt, matching rules (explicitly open in `16-business-transaction-flows.md`).
4. **Inventory policy** — stock dimensions, in-transit, negative stock, lots/serials, valuation.
5. **Sales policy** — price, tax, currency, revenue recognition, backorder/return.
6. **Production policy** — BOM effectivity, costing, yield, variance.
7. **HR policy** — employee-vs-login identity, jurisdiction, data minimization, payroll scope.
8. **System policy** — numbering gap policy, document types, workflow rule ownership.
9. **Integration** — reserved; no work until an ADR approves a specific integration.

---

## 7. Recommended remediation order

1. **A-03** (one-line CI fix) — cheapest possible increase in assurance; protects everything else.
2. **A-05 + A-01** (owner decisions) — both unblock honest documentation and future architecture.
3. **A-06 → A-07** (provisioning, then membership/scoped-access API) — the functional gate.
4. **A-10 + A-13** (audit store, idempotency) — required before the first ERP write path, cheap while the codebase is small.
5. **A-09, A-12, A-08** (break-glass, session admin, DENY UI) — close declared-but-unreachable capabilities.
6. **A-02, A-17, A-11** (documentation and drift) — keep the record trustworthy as modules land.
7. **A-14, A-15, A-18** — hygiene, whenever convenient.

---

## 8. What this audit did not do

- No test, build, lint, typecheck or Prisma command was executed.
- No migration was applied, created, modified or reverted.
- No SQL was executed and no database was connected to.
- No Docker command was run.
- No application source, schema, migration or configuration file was changed.
- `docs/research/` was not read into scope, modified, or staged.
- Nothing was committed, pushed, stashed or reset.

The only files written are the four audit deliverables in `docs/phase-0.3/`.
