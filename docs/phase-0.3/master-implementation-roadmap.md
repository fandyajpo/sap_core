# SAP Core — Master Implementation Roadmap

**Baseline:** `862eb005cd368c4bf4246c278cb049a3aadc6e46` (branch `feat/ui-quality-gate`)
**Date:** 2026-11-11
**Rule:** every item carries its own database, backend, frontend, authorization, test and acceptance scope. No item is "done" because a model or a route exists.

Status vocabulary is the same as the [implementation status matrix](implementation-status-matrix.md): `IMPLEMENTED`, `PARTIAL`, `MISSING`, `NOT TESTED`, `BLOCKED`. In this roadmap the **Status** column describes the current state of the item, not its target.

---

## 0. How this roadmap is built

Three facts from the audit drive the ordering:

1. **The platform is real; the business modules are absent.** Identity, tenancy, authorization, governance and DENY are implemented and CI-tested. Every ERP schema is an empty namespace.
2. **The Core API is narrower than the Core domain.** Membership and scoped-access lifecycles exist as tested services with **no HTTP surface**. Provisioning of Organization/Company/Plant does not exist at all — a new tenant cannot be created through the application.
3. **V04–V10 are still BLOCKED.** Application-layer evidence is strong; hosted-provider privilege, migration integrity, pooling, cancellation, error classification and production security boundaries are not evidenced.

Consequence: **finish the tenant lifecycle before starting Master Data.** Every ERP module consumes `organizationId`/`companyId`/`plantId` from a trusted context. Building Procurement on top of a tenant model that cannot provision a tenant would force rework in every module.

### Dependency spine

```
R01 validation gate
   └─> R02 core lifecycle (provisioning + membership + scoped access API + UI)
          └─> R03 authorization hardening (CASL decision, break-glass, audit)
                 ├─> R04 master data
                 │      ├─> R05 procurement ─┐
                 │      ├─> R06 inventory  ──┤
                 │      ├─> R07 sales ───────┤
                 │      ├─> R08 finance ─────┤
                 │      ├─> R09 production ──┤
                 │      └─> R10 HR           │
                 └─> R11 system platform ────┘
                            └─> R12 reporting / integration
                                       └─> R13 production hardening
```

### Completion gates

| Gate | Clears when | Blocks |
|---|---|---|
| **G1 — Technical foundation** | V04–V10 are PASS with reproduced evidence | Nothing may be called production-capable |
| **G2 — Tenant-ready Core** | R02 complete: a tenant can be created, staffed, scoped and navigated end to end through the API and UI | All ERP modules |
| **G3 — Governance-complete** | R03 complete: CASL decision recorded, break-glass and audit implemented, session administration | Sensitive Finance/HR operations |
| **G4 — Module acceptance** | Each module's own acceptance table is green in CI, including adversarial tenant-isolation tests | That module's production use |
| **G5 — Production readiness** | R13 complete: hosted privilege limitation accepted in writing, backups, observability, DR rehearsed | Production traffic |

---

## R01 — Phase 0.3 technical validation

Module: platform. No product behavior. Every item is evidence work, not feature work.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R01-01 | V04 acceptance and closure (hosted gate) | — | None (read-only inspection) | None | None | Owner sign-off on residual risk | Hosted read-only identity/privilege verification, current hosted migration state, documented provider limitation | V04 PASS **or** a written owner decision that V04 is conditionally accepted with RLS explicitly excluded as a boundary | BLOCKED |
| R01-02 | V05 migration/schema integrity | R01-01 | All schemas | Prisma Migrate | None | None | Clean-DB replay, drift detection, rollback/recovery rehearsal, `_prisma_migrations` assertions | Fresh replay and upgrade path both reproduce the same catalog; drift job fails CI on divergence | PARTIAL (replay covered by `v04-pinned-replay`; drift/recovery not) |
| R01-03 | V06 transaction and concurrency | R01-02 | `core` | Transaction boundaries | None | Concurrency-safe authorization | Deterministic concurrency schedules for membership, assignment, grant and financial/stock invariants | Every documented race is either serialized or explicitly rejected; no lost update | PARTIAL |
| R01-04 | V07 pooling and session-context isolation | R01-03 | `core` | Pool usage, GUC lifetime | None | Session lock under pooled reuse | Pool-reuse test proving no tenant GUC or session identity leaks between requests | 1,000 interleaved pooled operations show zero context bleed | BLOCKED |
| R01-05 | V08 query cancellation and workload bounds | R01-04 | `core` | Timeouts, cancellation | None | None | Statement timeout, cancellation, bounded-workload and safe-retry tests | A cancelled request leaves no partial state and no held lock | BLOCKED |
| R01-06 | V09 error classification and recovery | R01-05 | `core` | Error taxonomy | UI error states | No information leak through errors | SQLSTATE/Prisma/provider taxonomy, redaction, retry, ambiguous-outcome tests | Errors map to stable codes; no secret or SQL text reaches the client | BLOCKED |
| R01-07 | V10 security and privilege boundaries | R01-06 | All schemas | Role model | None | Least privilege | Least-privilege role verification, secret handling, authz boundary and negative security tests | Privilege matrix matches `docs/operations/production-database-roles.md` | BLOCKED |
| R01-08 | CI gate completeness | — | None | None | None | None | Run `test:v04-integration-safety` and `test:v04-server-boundary` in the `static` job | Every `test:*` script in `package.json` is executed by CI or explicitly excluded with a reason | IMPLEMENTED (all 30 `test:*` scripts run across the 10 jobs; the two guard suites run in `static`) |
| R01-09 | Refresh the validation execution register | R01-01…R01-08 | None | None | None | None | Register header/baseline/table updated to current HEAD | No stale baseline commit or stale job count remains in the register | PARTIAL |

---

## R02 — Core organization lifecycle

Module: Core. This is the gate to everything else. Today a tenant cannot be created through the application.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R02-01 | Organization provisioning (create/rename) | R01-08 | `core.organization` | Transaction-bound service; creator becomes initial member | Create-organization form | Authenticated user; creator receives `ORG_OWNER` atomically | Unit + HTTP: creation, duplicate handling, creator-membership atomicity, rollback on failure | Creating an Organization produces exactly one membership with `ORG_OWNER` in one transaction | MISSING |
| R02-02 | Company provisioning | R02-01 | `core.company` | Service with Organization-ancestry validation | Company create/edit screens | `company.manage` at Organization scope | HTTP: success, foreign-Organization denial, missing Organization 404 | Company can only be created inside the actor's Organization | MISSING |
| R02-03 | Plant provisioning | R02-02 | `core.plant` | Service validating Company ancestry | Plant create/edit screens | `plant.manage` at Company scope | HTTP: success, Company-from-other-Organization denial, sibling-Plant isolation | Plant creation requires an authorized Company target | MISSING |
| R02-04 | Organization membership lifecycle API | R02-01 | `core.organization_membership` | Expose existing slot rules via a service + routes | Member invite/suspend/restore/revoke UI | `organization.members.manage` | HTTP lifecycle matrix, invite → accept, slot conflict 409, self-revocation rules, audit | Every lifecycle transition is authorized, audited and idempotent on retry | PARTIAL (DB + tests only; no service/API) |
| R02-05 | Scoped access API (CompanyMembership / PlantAssignment) | R02-04 | `core.company_membership`, `core.plant_assignment` | Wrap `scoped-access-service.ts` behind the session-bound adapter and authorization | Company/Plant access management UI | `company.members.manage`, `plant.assignments.manage` | HTTP lifecycle matrix built on the existing `d6` cases; denied-write assertions | Existing `d6` guarantees are reachable over HTTP with identical behavior | PARTIAL (service + `d6` tests; no API) |
| R02-06 | Membership & scoped-access UI | R02-04, R02-05 | None | None | Member detail, scope assignment, effective-access view | Renders only authorized actions | UI unit tests + HTTP contract tests | UI exposes exactly the implemented endpoints; no dead affordance | MISSING |
| R02-07 | Tenant onboarding flow | R02-01…R02-03 | None | Orchestration | First-run wizard: organization → company → plant → invite | Actor must hold the relevant permission at each step | End-to-end HTTP test of a full onboarding | A new user can reach a working tenant with no manual SQL | MISSING |
| R02-08 | Tenant navigation shell | R02-07 | None | None | Organization switcher, Company/Plant breadcrumb, entry points from landing page | Context is server-resolved, never client-trusted | UI tests + adversarial URL substitution tests | Deep-linking to a foreign tenant renders 403, never partial data | PARTIAL (3 pages exist; no shell, no entry points) |

---

## R03 — Authorization and security governance

Module: Core/security. Closes governance items that are declared but unreachable, and resolves the CASL decision.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R03-01 | CASL adoption decision | — | None | Either adopt CASL or amend ADR-004 | None | Owner decision | Equivalence tests if adopted: every current permission decision reproduces under CASL | A recorded decision exists; no document claims CASL while the code does not use it | MISSING (mismatch) |
| R03-02 | Break-glass activation and review | R03-01 | `core.break_glass_access_audit`, `is_break_glass` columns | Activation with reason, time bound, reviewer | Activation dialog + audit view | Distinct from normal grants; never self-approved where SoD applies | Grant/deny matrix, expiry, audit completeness, rejection of client-supplied flags | Break-glass is either fully implemented or removed from the schema claim | MISSING |
| R03-03 | Session administration | R03-01 | `core.session` | List and revoke sessions per user | Session list in account settings | `organization.members.manage` for others; self for own | Revocation ordering, pool-reuse isolation, foreign-session denial | An administrator can revoke a session and the protected path rejects it immediately | PARTIAL (sign-out only) |
| R03-04 | Permission catalog API and governance UI | R03-01 | `core.permission_definition`, `permission_delegation_policy` | Read-only catalog endpoint | Catalog + delegability view | `roles.read` | Contract + UI tests | Catalog is inspectable without granting mutation ability | PARTIAL |
| R03-05 | DENY policy UI | R03-04 | None (routes exist) | None (routes exist) | History/create/revoke screens wiring the existing hooks | `organization.members.manage` per existing service | UI tests + HTTP contract re-use | Existing unused client hooks (finding A-08) become reachable, or are deleted | MISSING |
| R03-06 | General audit trail (`system.audit_event`) | R03-01 | `system` schema + table | Append-only audit writer | Audit search UI | Auditor read permission | Append-only enforcement, actor attribution, cross-module events, no PII leakage | Sensitive mutations across Core write one queryable audit event | MISSING |
| R03-07 | Role revision concurrency and stale-version matrix | R03-04 | `core.role_definition` | Versioning | Revision UI | `roles.revise` | Success, denial, stale-version 409, concurrent revision | No revision can silently overwrite another | PARTIAL (malformed-body only) |
| R03-08 | Separation of duties | R03-02 | `core` | Policy evaluation | None | SoD rules | SoD denial tests | A user cannot both request and approve the same privileged grant | MISSING |
| R03-09 | Service identities | R03-06 | `core` | Non-human principal | None | Dedicated scope, no human permissions | Service-identity tests | Background jobs authenticate without borrowing a human identity | MISSING |

---

## R04 — Master Data

Module: Master Data. Owns business partners, products/materials, units. **Must not own** accounts/CoA (Finance-owned per P06).

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R04-01 | Master-data conventions and entity registry | R02-07 | `master_data` | Key normalization, effective dating, snapshot policy | None | `master_data.*` permission family introduced | Convention tests (normalization, uniqueness scope) | A written convention file exists and the first entity follows it exactly | MISSING |
| R04-02 | Business partner | R04-01 | `master_data.business_partner` | CRUD + lifecycle + dedupe | Partner list/detail | `master_data.partner.*` | Uniqueness, lifecycle, cross-tenant isolation | Partner records are scoped and cannot leak across tenants | MISSING |
| R04-03 | Customer/vendor roles | R04-02 | `master_data.partner_role` | Role assignment on a shared partner | Role management UI | Role-specific permissions | Role conflict and effective-date tests | A partner may be customer, vendor, or both without duplication | MISSING |
| R04-04 | Material / product | R04-01 | `master_data.material` | CRUD + lifecycle + units | Material list/detail | `master_data.material.*` | Key scope per company, lifecycle, snapshot on reference | Materials referenced by documents keep historical values | MISSING |
| R04-05 | Units of measure and conversion | R04-04 | `master_data.unit`, `unit_conversion` | Conversion graph, rounding policy | Unit management UI | `master_data.unit.*` | Conversion round-trip and precision tests | No lossy conversion passes silently | MISSING |
| R04-06 | Master-data UI shell | R04-02…R04-05 | None | None | Navigation + reusable forms | Renders authorized actions only | UI unit tests | Every screen maps 1:1 to an implemented endpoint | MISSING |
| R04-07 | Effective dating and historical snapshots | R04-02 | `master_data` | Temporal resolution | History view | None extra | Effective-date boundary tests | Documents resolve master data as of their own date | MISSING |

---

## R05 — Procurement

Module: Procurement. Owns requisitions, orders, receipts, vendor invoice records. Writes no inventory or finance tables.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R05-01 | Purchase requisition | R04-07 | `procurement.requisition`, `_line` | Lifecycle, approval hooks | Requisition list/detail | `procurement.requisition.*` | Lifecycle, partial approval, tenant isolation | Requisition moves through its approved states with audit | MISSING |
| R05-02 | Purchase order | R05-01 | `procurement.purchase_order`, `_line` | Lifecycle, terms snapshot, tolerance config | PO screens | `procurement.po.*` | Terms snapshot, partial quantities, amendment rules | Approved PO is immutable except through recorded amendments | MISSING |
| R05-03 | Goods receipt (via Inventory contract) | R05-02, R06-02 | `procurement.goods_receipt`, `_line` | Receipt header/lines; calls Inventory for movement | Receipt entry | `procurement.receipt.*` | Single-transaction receipt + movement, idempotent retry, over-receipt tolerance | One commit produces receipt + movement + balance; retry returns the original result | MISSING |
| R05-04 | Vendor invoice record | R05-03 | `procurement.vendor_invoice`, `_line` | Invoice capture, 2/3-way match evidence | Invoice screens | `procurement.invoice.*` | Match evidence, mismatch rejection, duplicate detection | Invoice state reflects matched quantities without writing Finance tables | MISSING |
| R05-05 | Procurement UI | R05-01…R05-04 | None | None | Document editors, match view | Per-action permissions | UI tests + contract tests | No UI action exists without a backing endpoint | MISSING |

---

## R06 — Inventory

Module: Inventory. Movement ledger is the factual record; balances are projections.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R06-01 | Storage locations | R02-03 | `inventory.location` | Location CRUD scoped to Plant | Location management | `inventory.location.*` | Plant-scope isolation | Locations cannot cross Plant boundaries | MISSING |
| R06-02 | Stock movement ledger | R06-01 | `inventory.stock_movement` | Append-only posting with idempotency key | Movement history | `inventory.movement.post` | Idempotent replay, ordering, immutability | Replaying a movement key never double-posts | MISSING |
| R06-03 | Balance projections | R06-02 | `inventory.stock_balance` | Concurrency-safe projection update | Balance view | `inventory.balance.read` | Concurrent posting under load; projection equals ledger sum | Projection reconciles to the ledger after every test scenario | MISSING |
| R06-04 | Transfers | R06-03 | `inventory.stock_transfer`, `_line` | Source/destination with in-transit policy | Transfer screens | `inventory.transfer.*` | Insufficient stock, same-location, in-transit, negative-stock decisions | Transfer is atomic and reconcilable; open policy choices are decided before coding | MISSING |
| R06-05 | Inventory policy (valuation, lots/serials) | R06-04 | `inventory` | Policy engine | Policy admin | Owner-approved policy | Policy invariant tests | Valuation rules are explicit and produce balanced Finance effects | MISSING |

---

## R07 — Sales and Distribution

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R07-01 | Quotation | R04-07 | `sales.quotation`, `_line` | Lifecycle, price/terms snapshot | Quotation screens | `sales.quotation.*` | Snapshot stability, validity dates | Accepted terms never change after the fact | MISSING |
| R07-02 | Sales order | R07-01 | `sales.sales_order`, `_line` | Commitment lifecycle, credit check hook | Order screens | `sales.order.*` | Partial fulfillment, amendment, cancellation | Order state is consistent with deliveries | MISSING |
| R07-03 | Delivery | R07-02, R06-03 | `sales.delivery`, `_line` | Fulfillment; Inventory reservation/issue contract | Delivery screens | `sales.delivery.*` | Reservation, issue, backorder policy | Delivery and stock move in one bounded transaction | MISSING |
| R07-04 | Billing document | R07-03 | `sales.billing_document`, `_line` | Billing lifecycle; hands source identity to Finance | Billing screens | `sales.billing.*` | Posting idempotency, credit/return flows | Finance receives a stable source identity exactly once | MISSING |
| R07-05 | Sales UI | R07-01…R07-04 | None | None | Document pipeline view | Per-action permissions | UI + contract tests | End-to-end quote → order → delivery → billing is navigable | MISSING |

---

## R08 — Finance and Accounting

Module: Finance. Sole owner of CoA, accounts, journals, AP/AR and accounting effects.

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R08-01 | Chart of accounts and account identities | R04-01 | `finance.chart_of_accounts`, `account` | Company-level CoA, hierarchy | CoA editor | `finance.coa.*` | Company scope, hierarchy invariants, duplicate accounts | Each Company has an independent CoA | MISSING |
| R08-02 | Account revisions and activation | R08-01 | `finance.account_revision` | Versioned revisions, activation transition | Activation UI | `finance.coa.activate` | Revision immutability, activation gating | Activation is separate from approval and gated by readiness checks | MISSING |
| R08-03 | Journal entries and balanced lines | R08-02 | `finance.journal`, `journal_line` | Exact decimals, balance validation | Journal entry | `finance.journal.*` | Balance enforcement, rounding, immutability after posting | Unbalanced journals are impossible | MISSING |
| R08-04 | Posting rules and idempotency | R08-03 | `finance.posting_rule`, `posting_identity` | Source-identity idempotency | None | `finance.posting.post` | Double-post rejection, ambiguous-outcome recovery | Replaying a source document never posts twice | MISSING |
| R08-05 | AP/AR subledger | R08-03 | `finance.ap_ar` | Subledger lifecycle, reconciliation | AP/AR screens | `finance.ap.*`, `finance.ar.*` | Reconciliation to GL, aging | Subledger ties to GL at every period close | MISSING |
| R08-06 | Fiscal calendar and periods | R08-03 | `finance.fiscal_year`, `period` | Period state machine | Period admin | `finance.period.*` | Closed-period rejection | Posting into a closed period is impossible | MISSING |
| R08-07 | Finance UI | R08-01…R08-06 | None | None | CoA, journal, period, AP/AR screens | Per-action permissions, SoD | UI + contract + SoD tests | Finance screens expose no unauthorized posting ability | MISSING |

---

## R09 — Production

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R09-01 | BOM and revisions | R04-04 | `production.bom`, `_component`, `_revision` | Revisioned recipe | BOM editor | `production.bom.*` | Revision effectivity, component validity | A released order keeps its BOM snapshot | MISSING |
| R09-02 | Work centers and routings | R09-01 | `production.work_center` | Capacity references | Work center admin | `production.workcenter.*` | Scope isolation | Work centers are Plant-scoped | MISSING |
| R09-03 | Production orders | R09-01 | `production.production_order` | Release snapshot, requirements | Order screens | `production.order.*` | Release snapshot immutability | Released orders cannot silently re-read master data | MISSING |
| R09-04 | Confirmations and inventory effects | R09-03, R06-02 | `production.confirmation` | Actual consumption/output via Inventory | Confirmation entry | `production.confirm.*` | Consumption/output balance, scrap/yield | Confirmation and stock facts never diverge | MISSING |
| R09-05 | Production UI | R09-01…R09-04 | None | None | Planning + execution views | Per-action permissions | UI + contract tests | Execution screen maps to implemented endpoints only | MISSING |

---

## R10 — Human Resources

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R10-01 | Employee identity decision | R03-01 | `human_resources` | Employee vs login-link policy | None | Owner decision | — | A recorded decision distinguishes employee records from `core.user` logins | MISSING |
| R10-02 | Employee, department, position | R10-01 | `human_resources.employee`, `department`, `position` | CRUD + org chart | HR screens | `hr.*` with data minimization | Sensitive-field access tests | Only authorized roles read sensitive fields | MISSING |
| R10-03 | Attendance | R10-02 | `human_resources.attendance` | Recording + corrections | Attendance screens | `hr.attendance.*` | Correction audit | Corrections are audited, never silent | MISSING |
| R10-04 | Payroll scope decision | R10-02 | `human_resources.payroll*` | Jurisdiction and scope | None | Owner decision | — | Payroll is either explicitly in scope with rules, or explicitly excluded | MISSING |

---

## R11 — System platform

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R11-01 | System settings | R03-06 | `system.setting` | Typed settings with validation | Settings admin | `system.settings.*` | Validation, audit | Every setting change is audited | MISSING |
| R11-02 | Audit event store | R03-06 | `system.audit_event` | Append-only writer + query API | Audit search | Auditor role | Append-only, retention | Audit is queryable and tamper-evident by append-only policy | MISSING |
| R11-03 | Number ranges | R11-01 | `system.number_range` | Gap-free or gap-tolerant allocation per approved policy | Range admin | `system.numbering.*` | Concurrency, gap policy | Concurrent allocation never duplicates a number | MISSING |
| R11-04 | Document types | R11-01 | `system.document_type` | Type registry used by modules | Type admin | `system.document.*` | Referential integrity | Modules reference types, never hard-code them | MISSING |
| R11-05 | Workflow rules | R11-04 | `system.workflow_rule` | Rule evaluation | Rule admin | Owner decision on scope | Determinism tests | Rule evaluation is deterministic and audited | MISSING |

---

## R12 — Reporting and approved integrations

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R12-01 | Reporting read models | R04…R11 | Read-only views over module tables | Query service with predicate pushdown | Report screens | Report-specific permissions | Cross-tenant isolation, export authorization | Reports never bypass module permissions | MISSING |
| R12-02 | Export authorization and audit | R12-01 | `system.audit_event` | Export pipeline | Export UI | Separate export permission | Export audit, PII redaction | Every export is authorized and audited | MISSING |
| R12-03 | Integration ADR (reserved schema) | R01-01 | `integration` | None | None | Owner approval | — | `integration` stays empty until an ADR explicitly approves a use | MISSING (correctly reserved) |

---

## R13 — Production hardening

| ID | Module / feature | Depends on | DB scope | Backend scope | Frontend scope | Authorization | Test requirements | Acceptance criteria | Status |
|---|---|---|---|---|---|---|---|---|---|
| R13-01 | Hosted provider decision and privilege acceptance | R01-01 | Hosted | None | None | Owner sign-off | Read-only hosted verification | A written decision records the superuser-credential residual risk or moves off Prisma Postgres | BLOCKED |
| R13-02 | Environment separation and deployment config | R13-01 | Hosted | Runtime config | None | Secrets per environment | Deployment smoke tests | No CI job can reach production | BLOCKED |
| R13-03 | Backup and recovery rehearsal | R13-01 | Hosted | None | None | None | Restore drill with RPO/RTO measurement | A restore is proven, not assumed | BLOCKED |
| R13-04 | Observability | R13-02 | None | Structured logs, metrics, traces | None | No PII in logs | Alerting on authz denials and errors | A denied request and a failed transaction are both observable | MISSING |
| R13-05 | Secrets management | R13-02 | None | Secret rotation | None | Rotation without downtime | Rotation drill | Rotating `BETTER_AUTH_SECRET` and DB credentials has a rehearsed procedure | MISSING |
| R13-06 | Performance and load validation | R13-04 | Hosted | Query/index tuning | None | None | Load test at target concurrency | p95 targets are measured, not estimated | BLOCKED |
| R13-07 | Operational runbooks | R13-03 | None | None | None | On-call procedure | Runbook review | Every failure mode in R01-06 has a runbook | PARTIAL |

---

## Recommended first implementation slice

**R02-01 + R02-02 + R02-03 + R02-04 + R02-05 + R02-07**, delivered as one vertical slice, preceded by **R01-08** (a one-line CI fix).

Rationale, from the audit:

- Provisioning is the only true zero: no code path creates an Organization anywhere.
- Membership and scoped-access lifecycles already exist and are tested (`d1`, `d6`); exposing them is adapter and authorization work, not new domain design.
- Every ERP module in R04–R12 consumes a tenant context that this slice makes real.
- It closes the largest *functional* gap without touching schema, policy or unresolved business rules.

Suggested order inside the slice: `R01-08` → `R02-01` → `R02-02` → `R02-03` → `R02-04` → `R02-05` → `R02-07` → `R02-06/R02-08` (UI last, against a frozen contract).

Do **not** start R04 before G2 clears. Building Master Data against a tenant that cannot be provisioned guarantees rework in every module.

---

## What must not start yet

| Item | Why |
|---|---|
| R04-01 onward | Requires a provable tenant lifecycle (G2) |
| R08 Finance | Requires approved accounting/fiscal policy; also G3 (SoD, audit) |
| R10-04 Payroll | Jurisdiction and scope are unresolved owner decisions |
| R12-03 Integration | Reserved until an explicit ADR |
| Any RLS-dependent control | Hosted credential is a superuser; RLS cannot be represented as a production boundary (R13-01) |

---

## Traceability

| Roadmap phase | Status matrix rows |
|---|---|
| R01 | P-01…P-07 |
| R02 | C-05…C-14, C-32, C-35 |
| R03 | C-15…C-26, C-27 |
| R04…R12 | M-01…M-10 (all MISSING) |
| R13 | C-30, C-31 and the register's V07–V10 |
