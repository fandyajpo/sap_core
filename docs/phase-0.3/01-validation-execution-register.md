# Phase 0.3 — Technical Validation Execution Register

**Overall state:** `IN_PROGRESS`  
**Baseline commit inspected:** `708bbadbcc80f4bf9f3cbbddd103c9d6077ae032` (branch `transfer/organization-workspace-ui`; the working tree also holds uncommitted changes, recorded but never counted as evidence — each section below states the baseline it was taken at)  
**Rule:** A validation is PASS only when reproducible evidence exists. Missing artifacts are BLOCKED / NOT RUN, never PASS and never automatically FAIL.

| ID | Validation | Current state | Exit evidence |
|---|---|---|---|
| V00 | Repository baseline inspection | `PASS` (inventory only) | [Baseline assessment](00-repository-baseline-assessment.md) |
| V01 | Prisma multi-schema validation | `PASS` | PostgreSQL 17.6; Prisma 7.10.1 validation and Client generation; all ten PostgreSQL schemas physically verified; initial migrations applied and database status up to date; fresh disposable database reproducibility verified |
| V02 | Cross-schema relation validation | `PASS` | Cross-schema relation migration applied; PostgreSQL FK metadata verified; orphan reference rejected; `ON DELETE CASCADE` behavior verified; test transaction rolled back |
| V03 | Better Auth canonical identity | `PASS` | Local suite: 5 passed, 0 failed; all 6 migrations replayed on disposable PostgreSQL 17.6 with schema up to date; both X06 FKs inspected as `ON DELETE RESTRICT`; GitHub Actions run [#19](https://github.com/fandyajpo/sap_core/actions/runs/42152029847) passed `static` and `v03-integration` |
| V04 | Tenant isolation and RLS | `BLOCKED` | Partial V04.4 case evidence, including bounded D14 migration-8 history-protection PASS evidence (42/42 assertions) and bounded FK Catalog / Action Verification PASS on exactly migrations 1–8 (19/19 expected FKs; all ordered tuples, names, actions, and `convalidated` values matched; migration 9 excluded; SQL/TSV evidence verified and temporary resources cleaned). Separate V04.5.1 evidence records a nine-migration fresh replay and catalog counts of 10 schemas, 18 tables, 19 FKs, 55 indexes, and 9 migration records. The 55-index figure is a count, not an individual audit of every index. See the [FK audit](v04-fk-catalog-action-verification.md), [V04.4 execution record](v04.4-execution-record-2026-11-07.md), and [V04.5.1 record](v04.5.1-x06-forward-migration-note.md). Application authorization and the implemented protected API slice have bounded implementation/CI evidence. Session-revocation HTTP request-first ordering, sign-out-first denial, injected database failure, and session-lock pool reuse are covered by PR #64; [Run #42597914590](https://github.com/fandyajpo/sap_core/actions/runs/42597914590) passed all eight jobs. Hosted runtime-role/deployment verification and production smoke testing remain NOT VERIFIED. V04 remains blocked pending the hosted gate. |
| V05 | Migration/schema integrity | `BLOCKED` | Clean database migration, repeatability, drift and recovery evidence |
| V06 | Transaction/concurrency | `BLOCKED` | Interactive transaction, rollback, idempotency, race and financial/stock integrity tests |
| V07 | Pooling/session context | `BLOCKED` | Pooled connection reuse, transaction-local context isolation, cleanup and failure tests |
| V08 | Query cancellation/workload controls | `BLOCKED` | Timeout, cancellation, bounded workload and safe retry evidence |
| V09 | Error classification/recovery | `BLOCKED` | SQLSTATE/Prisma/provider error taxonomy, redaction, retry and ambiguous-outcome tests |
| V10 | Security/privilege boundaries | `BLOCKED` | Least-privilege roles, secrets handling, authz boundaries, audit and negative security tests |

## V03 evidence and X06 implementation reconciliation

### Evidence recorded

- Better Auth `1.7.17` and Prisma `7.10.1` are pinned; Prisma Client generation passed.
- Earlier local V03 evidence recorded 3 passing tests before the X06 test additions; the current suite result supersedes it.
- Local validation passed: `pnpm db:validate`, `pnpm db:generate`, `pnpm lint`, `pnpm typecheck`, and `pnpm db:migrate:deploy`.
- `pnpm db:status` reported 6 migrations and that the database schema is up to date.
- `pnpm test:v03` passed: 5 tests, 0 failed.
- Clean migration replay deployed all 6 migrations successfully to a disposable PostgreSQL 17.6 instance; migration status confirmed the schema was up to date.
- Direct PostgreSQL inspection confirmed `session_userId_fkey` and `account_userId_fkey` both use `ON DELETE RESTRICT`.
- GitHub Actions run [#19](https://github.com/fandyajpo/sap_core/actions/runs/42152029847), for commit `a86f22e5a01a7be41d20ba398840e32b55f56cf6`, succeeded: `static` and `v03-integration` both reported `SUCCESS`.
- The integration job completed PostgreSQL initialization, Prisma validation and generation, migration deploy/status, Next.js readiness, and `pnpm test:v03` successfully.

### X06 validated; V03 PASS

P05 X06 is `OWNER_APPROVED` and final: `core.session.userId` → `core.user.id` and `core.account.userId` → `core.user.id` both require `ON DELETE RESTRICT`. The Prisma schema and Better Auth config encode the policy, including explicit `user.deleteUser.enabled: false`; no Admin plugin or custom deletion endpoint is configured. Integration tests cover independent session/account FK restrictions, blocked hard deletion, database-backed sign-out revocation, successful and rejected account unlink attempts, and RESTRICT-safe cleanup. The forward migration preserves `ON UPDATE CASCADE`; previously applied migrations and migration history remain unchanged. Local validation, clean migration replay, direct FK inspection, and GitHub Actions run #19 provide the required V03 evidence. V03 is `PASS`; this does not clear V04–V10 or the Phase 1 gate.

Historical V03 baseline: the earlier migration retained `ON UPDATE CASCADE`. The V04.5.1 forward migration supersedes that action with `ON UPDATE RESTRICT` for both Session and Account; see the [V04.5.1 X06 note](v04.5.1-x06-forward-migration-note.md).

### Reproduction commands

From the `Sap Core` repository root, the following sequence reproduces the local validation checks. The GitHub Actions integration job independently runs V03 against its isolated PostgreSQL service:

1. `docker compose up -d postgres`
2. `pnpm db:validate`
3. `pnpm db:generate`
4. `pnpm lint`
5. `pnpm typecheck`
6. `pnpm db:migrate:deploy`
7. `pnpm db:status`
8. `pnpm test:v03`

## V04.4 partial execution evidence — 2026-11-07

The isolated V04.4 execution is documented in
[v04.4-execution-record-2026-11-07.md](v04.4-execution-record-2026-11-07.md).

Observed results include:

- Prisma 7.10.1 schema validation and Client generation passed.
- Fresh seven-migration replay and staged six-plus-one upgrade replay passed.
- Both databases reported migration status up to date.
- Inspected FK/index catalogs matched between fresh and upgrade replay.
- Selected OrganizationMembership, CompanyMembership, and PlantAssignment
  partial-unique behavior tests passed.
- Four composite FK positive/negative transactional tests passed.

This is partial structural feasibility evidence only. Concurrency cases,
remaining lifecycle/history cases, D5 cardinality, role-edge behavior,
application authorization, protected operations, RLS, and application-level
tenant isolation remain unestablished or NOT RUN.

V04 remains `BLOCKED`; V05–V10 remain `BLOCKED`; Phase 1 remains `BLOCKED`.
This evidence update does not clear or promote any validation gate.

## Execution sequence

### Stage 1 — Establish reproducible harness

- Confirm exact Node.js and package-manager policy.
- Pin Next.js, React, TypeScript, Prisma CLI and Prisma Client as a compatible set.
- Add a disposable PostgreSQL environment.
- Add the ten-schema Prisma proof of concept without implementing ERP workflows.
- Add deterministic install, lint/typecheck, Prisma validate/generate/migrate and test scripts.
- CI runs ten jobs on pull requests and on manual dispatch only — never on pushes to `main`; the job and suite inventory is in the R01-08 section below.

### Stage 2 — Database architecture proof

- V01 and V02 are passed as recorded above.
- Validate migration history, drift handling and clean bootstrap for V05.
- Exercise transaction, concurrency, pooling and session context for V06/V07.
- Exercise cancellation, workload bounds and error recovery for V08/V09.

### Stage 3 — Identity, authorization and security proof

- Validate Better Auth adapter compatibility and canonical `core.user` mapping.
- Validate CASL separately from authentication.
- Validate organization/company/plant isolation and selected RLS boundaries.
- V03 is passed; continue applicable P10 session-governance and security/privilege validation for V04/V10.

### Stage 4 — Gate review

- Attach command output, test reports, migration evidence and relevant commit references.
- Record residual risks and deviations.
- Clear only gates whose complete acceptance criteria are evidenced.
- Keep Phase 1 blocked while any required gate remains unresolved.

## Current blocker

V01, V02, and V03 are `PASS` based on the evidence recorded above. V04–V10 remain `BLOCKED` pending their own acceptance criteria. Phase 1 remains blocked until the applicable V04–V10 gates are completed and evidenced.

This register is an execution tracker, not evidence that blocked validations have passed.

### V04.4 supplemental X01–X05 evidence — 2026-11-07

A second isolated PostgreSQL 17.6 run (run ID `9e176ea3b14a4668acb4462c832cadd4`) added the following evidence:

- Two valid tenant hierarchies and their membership/assignment chains inserted successfully as positive controls.
- Six negative FK cases across X01–X05 were rejected by their expected named constraints.
- Two referenced Company parent-key updates (`organizationId` and `id`) were rejected by `plant_organizationId_companyId_fkey`.
- All test fixtures were rolled back; verification returned zero residual rows for all seven fixture entity types.

Detailed cases and limitations are recorded in `v04.4-execution-record-2026-11-07.md` under “Supplemental X01–X05 runtime evidence”.

This evidence does not test concurrency, complete membership lifecycle behavior, D5 cardinality, role-edge behavior, authorization, protected operations, RLS, or application tenant isolation. V04 remains BLOCKED; no gate promotion is claimed.

### V04.4 supplemental D5/D1/D6 and role-edge evidence — 2026-11-07

A further isolated PostgreSQL 17.6 execution (run ID `22e1b72960eb4eab910774b40a9181b7`) recorded bounded runtime evidence:

- D5: one Organization accepted multiple Companies; a Company with a nonexistent Organization was rejected.
- D1: selected membership lifecycle cases passed, and a two-connection concurrent duplicate ACTIVE membership was rejected by `organization_membership_user_slot_key`.
- D6: selected CompanyMembership and PlantAssignment lifecycle cases passed. Concurrent duplicate pair insertions were rejected by `company_membership_user_company_current_key` and `plant_assignment_user_plant_current_key`.
- D7/D8/D14: the six typed Role Assignment FK edges used RESTRICT/RESTRICT; referenced parent and Role Definition deletion/key updates were rejected; Role Definitions could be disabled.

Important gaps remain: the database permits direct deletion of revoked Role Assignment rows; typed role-scope and owner/kind validation were not demonstrated in Core; unreferenced-key immutability was not established. Suspended-access authorization, permission catalog, grant matrix, cross-scope inheritance, protected operations, RLS, application tenant isolation, and concurrent parent mutation/child insertion were not validated.

All seven D1/D6 fixture categories were verified at zero after cleanup. This is supplemental case-level evidence only. V04–V10 and Phase 1 remain BLOCKED; no gate promotion is claimed. Detailed results and limitations are in `v04.4-execution-record-2026-11-07.md` under “Supplemental D5/D1/D6 and D7/D8/D14 runtime evidence”.



## D9–D13 source and evidence reconciliation — HEAD `cd183e4`

**Checked-in source:** `prisma/schema.prisma` and migration 7, `20261107112700_v0451_tenant_scope_schema`, contain the X01–X05 tenant models, Prisma relations, FK DDL and supporting keys/indexes. Migration 8 is D7; migration 9 is D8. No new migration is indicated by the reviewed source evidence.

**Database status at the time of this reconciliation:** No current/live database was queried. The V04.4 runs were historical seven-migration replays at an earlier baseline. A later, separate V04.5.1 fresh replay of all nine migrations in a local disposable PostgreSQL environment is recorded below; it does not establish the state of any current, hosted, or production database.

**Historical structural evidence:** The V04.4 execution record documents valid hierarchy inserts, six selected wrong-parent/missing-parent FK rejections, two referenced Company key-update rejections, and separate selected D5/D1/D6 and role-edge behavior. These remain bounded case-level results; see that record for exact scope and gaps.

**Integration-test and application evidence:** The checked-in D6 scoped-access and D7/D8 integration suites exercise selected service workflows. The scoped-access service creates CompanyMembership and PlantAssignment with transactional parent checks. The reviewed source search found no Organization, Company, or Plant provisioning/creation workflow. Structural FKs do not provide active-membership authorization.

## V04.5.1 fresh replay and FK catalog audit — 2026-11-08

A separate local disposable-PostgreSQL validation applied all nine checked-in migrations successfully to a fresh database; `prisma migrate status` reported that the database was up to date. The catalog audit reported 10 schemas, 18 tables, 19 foreign keys, 55 indexes, and 9 migration records. All 19 FKs were validated: 18 `core` FKs use `RESTRICT`/`RESTRICT`, and `master_data.validation_references.validation_record_id` uses `CASCADE`/`CASCADE` as specified by the Prisma schema and migration. The 55-index figure is a count, not a claim that every index was individually checked. See the [V04.5.1 execution record](v04.5.1-x06-forward-migration-note.md).

This local replay is separate from GitHub CI for commit `472a920`; CI completed automatically after push with `static` and `v03-integration` both `PASS`, and did not perform or establish the nine-migration replay. No tests were manually run by the user, and the user performed no database operations as part of that CI run. `git diff --check` is `NOT RUN` because no terminal command tool was available.

V04 remains `BLOCKED`; V05–V10 and Phase 1 remain `BLOCKED`. This replay and catalog audit do not establish complete V04 acceptance, current/live database state, application authorization, protected operations, RLS, or application tenant isolation. The reported D14 revoked-RoleAssignment deletion discrepancy remains a separate investigation. No database command, test, migration, or replay was run for this documentation update.


## D14 migration-8 Role Assignment history protection — bounded PASS evidence

The isolated run `be466697eab242d59088eb6efb0f1c37`, sourced from commit `928260b25309163e26cb616a50e2107e9a42e54d` on PostgreSQL `17.6`, applied exactly migrations 1–8. Migration history contained eight successful, non-rolled-back migrations; migration 8 was `20261107130000_d7_typed_role_assignments`, and migration 9 was neither copied nor applied.

Six fixtures (two per Role Assignment table) were preserved. The run passed 42/42 SQL assertions across `core.organization_role_assignment`, `core.company_role_assignment`, and `core.plant_role_assignment`: first revocation succeeded in each table, all expected rejection cases returned SQLSTATE `55000`, protected rows remained preserved, and the test transaction rolled back successfully. Evidence preservation was verified; the exact disposable container and workspace were removed, with no images or volumes removed. Detailed results are in the [V04.4 execution record](v04.4-execution-record-2026-11-07.md).

**Result: PASS for the tested migration-8 history-protection cases only.** The earlier run `22e1b72960eb4eab910774b40a9181b7` remains unchanged, including its observed successful deletions; its exact migration baseline remains unverified, so the new result does not retroactively explain or rewrite that observation. This bounded evidence does not promote V04: V04 remains `BLOCKED`, and V05–V10 and Phase 1 remain `BLOCKED`.



## FK Catalog / Action Verification — bounded PASS

Run `0ce2c3bc1f384957894e3c3c32b08595` applied exactly migrations 1–8; migration 9 was not applied. The read-only catalog query found all 19 expected FKs: 18 `core` RESTRICT/RESTRICT constraints and one V02 `master_data` CASCADE/CASCADE control. Ordered source/target columns, constraint names, actions, and `convalidated = true` matched the matrix for every row. SQL and TSV evidence were preserved and verified; the temporary container and workspace were cleaned up, and the evidence directory remains preserved. See the [audit procedure](v04-fk-catalog-action-verification.md) and [V04.4 execution record](v04.4-execution-record-2026-11-07.md).

**Result: BOUNDED PASS for FK catalog metadata on migrations 1–8 only.** This does not establish runtime referential behavior or promote V04; V04 remains `BLOCKED`.

## Next NOT RUN validation in technical-feasibility plan order

Per Section 5 matrix order in the technical-feasibility plan, D5 zero-to-many Organization→Company cardinality has now passed on both verified migrations 1–8 replay targets; see [D5 baseline execution record](v04.6-d5-baseline-execution-record-2026-11-09.md). The next NOT RUN case is X01 / D9, which remains separate and requires its own runtime checks for NULL rejection, missing-parent rejection, referenced-parent deletion and key-update restrictions, and unchanged rows after rejected operations. Then proceed through X02–X05, including X02 parent-mutation/child-insert concurrency. The historical D5 run remains baseline-unverified and is not used as evidence for this bounded PASS. A same-transaction Core fallback is applicable only if a concrete Prisma/provider mapping limitation is demonstrated.


## V04.6 D5 baseline cardinality verification — 2026-11-09

D5 completed on both isolated migrations 1–8 replay targets (fresh and staged). The Organization-with-zero-Companies, one-Organization-with-two-Companies, nonexistent-parent FK rejection, absence of an organizationId-only unique index, and zero-residual-fixture rollback assertions all passed. Both targets exposed the expected ordinary `organizationId` index and composite unique `(organizationId, id)` index. See the [D5 execution record](v04.6-d5-baseline-execution-record-2026-11-09.md) for run identity, migration scope, schema findings, and boundaries.

**Result: BOUNDED PASS for D5 only.** X01 / D9 runtime referential-action checks remain NOT RUN and require separate authorization. V04 remains BLOCKED; no gate promotion is implied.


## V04.6 X03 / D11 bounded execution — 2026-11-09

X03 / D11 passed on both recovered migrations 1–8 disposable replay targets (fresh and staged). Catalog preflight verified the two direct OrganizationMembership FKs to User and Organization, their required non-null scalar columns and TEXT/UUID types, validated status, and RESTRICT/RESTRICT actions. Transactional assertions verified valid membership inserts, duplicate ACTIVE/SUSPENDED slot rejection by the expected partial unique index, missing-parent rejection by each named FK, RESTRICT on referenced User/Organization key updates and deletes, coexistence of one ACTIVE with REVOKED and ENDED history, successful rollback, and zero residual fixture rows on both targets.

Detailed evidence and limitations: [X03 / D11 execution record](v04.6-x03-d11-referential-integrity-execution-record-2026-11-09.md). No X03 concurrency schedule was run; this is not complete D1/D3 lifecycle, authorization, RLS, application tenant-isolation, or V04 acceptance evidence.

**Latest V04.6 case register:** D5, X01/D9, X02/D10, and X03/D11 = BOUNDED PASS; X04/D12 and X05/D13 = NOT RUN. V04 remains **BLOCKED**; V05–V10 and Phase 1 remain **BLOCKED**.


## V04.6 X04 / D12 bounded execution — 2026-11-09

X04 / D12 completed with **BOUNDED PASS** on both recovered migrations 1–8 disposable replay targets (fresh and staged). Read-only preflight confirmed all three CompanyMembership FKs are present, validated, and RESTRICT/RESTRICT: direct `userId → User.id`, composite `(organizationMembershipId, userId, organizationId) → OrganizationMembership(id, userId, organizationId)`, and composite `(organizationId, companyId) → Company(organizationId, id)`. The required composite unique target keys and supporting indexes were present on both targets.

Transactional behavior assertions passed on both targets: a valid CompanyMembership inserted; membership/user mismatch and organization/membership mismatch were rejected by the expected OrganizationMembership composite FK; a Company from a different Organization was rejected by the expected Company composite FK; referenced OrganizationMembership and Company key updates/deletes were rejected; rollback completed; and all fixture residual counts were zero.

See [X04 / D12 execution record](v04.6-x04-d12-referential-integrity-execution-record-2026-11-09.md) for exact target identities, catalog results, assertions, and limitations. The direct User FK was verified through catalog metadata only; a missing-User insert and direct User parent update/delete were not separately exercised. No X04 concurrency schedule was run. This result does not establish complete D6 lifecycle behavior, application authorization, protected operations, RLS, application tenant isolation, hosted/production state, or full V04 acceptance.

**Latest bounded case register:** D5, X01/D9, X02/D10, X03/D11, and X04/D12 = BOUNDED PASS; X05/D13 = NOT RUN. V04 remains **BLOCKED**; V05–V10 and Phase 1 remain **BLOCKED**. This is an evidence update only; no schema, migration, policy, or gate state changed.


## V04.6 X05 / D13 PlantAssignment verification — 2026-11-09

X05 / D13 achieved **BOUNDED PASS** on both recovered migrations 1–8 disposable replay targets (fresh and staged). Read-only preflight confirmed three validated core.plant_assignment foreign keys, all using ON UPDATE RESTRICT ON DELETE RESTRICT: direct userId → User.id; (companyMembershipId, userId, organizationId, companyId) → CompanyMembership(id, userId, organizationId, companyId); and (organizationId, companyId, plantId) → Plant(organizationId, companyId, id). The required unique composite target keys and supporting indexes were present; fresh and staged catalog output matched.

Transactional assertions passed on both targets: a valid PlantAssignment inserted; User/CompanyMembership tuple mismatch, Company-scope mismatch, and Plant-scope mismatch were rejected by their expected composite FKs; referenced CompanyMembership and Plant key updates/deletes were rejected; the direct User FK was independently confirmed validated and RESTRICT/RESTRICT in catalog metadata; explicit rollback completed; and residual fixture counts were zero for all seven fixture entity types.

See [V04.6 X05/D13 execution record](v04.6-x05-d13-referential-integrity-execution-record-2026-11-09.md) for target identities, exact constraint names, assertions, and limitations. The direct User FK was catalog-verified but not separately behavior-tested with a nonexistent User or direct User parent update/delete. The run did not isolate an organizationId-only tuple mismatch or run a concurrency schedule. D6 status lifecycle/partial-unique behavior is a separate case and is not established by this X05 result. This does not establish application authorization, protected operations, RLS, application tenant isolation, hosted/production state, or full V04 acceptance.

**Latest bounded case register:** D5, X01/D9, X02/D10, X03/D11, X04/D12, and X05/D13 = BOUNDED PASS. V04 remains **BLOCKED**; V05–V10 and Phase 1 remain **BLOCKED**. No schema, migration, policy, or gate state changed.


## V04.6 PR #20 CI evidence reconciliation — 2026-11-09

PR [#20](https://github.com/fandyajpo/sap_core/pull/20) was merged to `main` as merge commit `f0a3f362ee22858d96933c940d3437b0a6533a81`. Its pull-request workflow run [#42557097851](https://github.com/fandyajpo/sap_core/actions/runs/42557097851) completed with conclusion `success`; all seven jobs and their steps passed:

- `static`: Prisma validate/generate, lint, and typecheck.
- `v03-integration`: V03 integration suite.
- `d1-integration`: D1 OrganizationMembership slot lifecycle and concurrent activation suite.
- `d6-integration`: D6 CompanyMembership and PlantAssignment lifecycle and concurrent terminal-status/replacement-insert suite.
- `d7-integration`: D7 typed Role Assignment integration suite, including direct insert-time scope/Role Definition mismatch rejection assertions.
- `d8-integration`: D8 Role Definition governance integration suite.
- `v04-pinned-replay`: exact eight-migration D14-A baseline replay and test; migration 9 applied as a staged upgrade; separate fresh nine-migration D14-B deployment and test. The job verified migration-history counts and successful status at each checkpoint.

The D14-A pinned source is commit `d27af783d3e9499a451331f720ec111e6b5e7049`, containing exactly migrations 1–8. D14-B was exercised against all nine migrations. The staged path applied migration 9 after the exact eight-migration baseline. These are disposable PostgreSQL CI targets, not hosted or production database evidence.

**Result:** the PR #20 CI evidence closes the previously recorded D1 and D6 runtime test gaps, D14-A/B execution gaps on the specified baselines, and the nine-migration staged-upgrade replay gap. Treat these as bounded CI results for the test scenarios and baselines actually executed, not as blanket proof of all tenant isolation behavior.

**V04 remains `BLOCKED`.** PR #20 does not establish the remaining application-level acceptance boundary: complete application authorization and tenant context enforcement, protected operations, RLS policy design/enforcement and pooled-session isolation, or end-to-end application tenant isolation. It also does not establish hosted/production database state. V05–V10 and Phase 1 remain independently blocked pending their own criteria.



## V04 application-layer findings reconciliation — 2026-11-09

**Reconciled main:** `b776451684c99f085ce5141b6e55324494d2c48d` (after PR #59).  
**CI evidence:** PR #59 head `fcc9260b9f5ac944a112f6ef0ca3e06ee8c44de6`, workflow run [#42589940309](https://github.com/fandyajpo/sap_core/actions/runs/42589940309), conclusion `success`; all eight jobs passed.  
**Database boundary:** Disposable PostgreSQL CI only. No hosted database was accessed or modified by this reconciliation.

The original application-layer source audit remains a historical record of findings at its audited revision. Its F-01–F-05 statuses are superseded by the merged implementation and evidence below; see [V04 application-layer acceptance reconciliation](v04-application-layer-acceptance-reconciliation-2026-11-09.md).

| Finding | Current disposition | Evidence |
|---|---|---|
| F-01 — unguarded membership/assignment persistence façade | **Implementation CLOSED** | PR #55 merged as `46a5c27943af26a856d855a80743d42cd545f780`. `scoped-access.ts` is server-only and exports only the transaction-capable persistence adapter; unguarded lifecycle convenience exports were removed. |
| F-02 — role-assignment production adapter | **Implementation CLOSED; CI PASS** | PR #56 hardened the transaction-bound service contract; PR #59 merged as `b776451684c99f085ce5141b6e55324494d2c48d`, wiring verified-session actor identity, transaction-bound authorization, guarded GET/POST endpoints, role-definition governance and adversarial HTTP tests. |
| F-03 — application-path adversarial integration coverage | **BOUNDED PASS for implemented API slice** | PR #57 merged as `8b3a5161f2c1c6fdbb23fb9f104b917ca2086e5d`; real Better Auth HTTP handlers are tested with a third principal in a separate Organization, anonymous and foreign-session denials, cross-Organization selector substitution, foreign role writes, and non-delegable custom-role create/revision checks. PR #59 adds role-assignment HTTP coverage. |
| F-04 — legacy non-transactional tenant resolver | **Implementation CLOSED** | PR #58 merged as `609b2cad20f108412ec83158ebfd08f818555767`; unused root-Prisma resolver and its obsolete core/test were removed. |
| F-05 — missing server-only markers | **Implementation CLOSED** | PR #55 adds `import "server-only"` to `src/lib/prisma.ts` and `src/lib/scoped-access.ts`; `test:v04-server-boundary` asserts the boundary and absence of unguarded lifecycle exports. |

### Bounded validation evidence

- The PR #59 workflow completed `static`, `v03-integration`, `d1-integration`, `d6-integration`, `d7-integration`, `d8-integration`, `v04-rls-integration`, and `v04-pinned-replay`: all eight succeeded.
- The V03 integration suite now exercises the production HTTP path with Better Auth session cookies and disposable PostgreSQL fixtures. It includes foreign-Organization member, Company, Plant and role reads; cross-Organization Company/Plant selector substitution; foreign role writes; non-delegable permission rejection; and no-persistence assertions for denied role changes.
- The role-assignment HTTP additions cover anonymous reads/writes, actor spoofing, unauthorized grants, cross-Organization grants/reads, successful verified-session grants, effective assignment reads and break-glass rejection.
- Local checks reported by the repository owner at PR head `fcc9260b9f5ac944a112f6ef0ca3e06ee8c44de6`: typecheck, build, role-assignment unit suite, production role-assignment authorization suite passed; lint had zero errors and one pre-existing warning in `tests/d6-scoped-access.integration.test.mjs`.
- These are bounded results for the implemented API paths and disposable CI targets. They do not prove that unimplemented future membership/assignment mutation routes or ERP operations are protected.

### Remaining boundaries

1. Hosted/production database role capability and deployment configuration remain **NOT VERIFIED**. The previously observed hosted credential had `rolsuper = true`; RLS must not be represented as a security boundary against arbitrary SQL executed with that credential. The accepted architecture keeps application-layer authorization as the primary request-path boundary and RLS as defense-in-depth, with backend/credential compromise remaining a residual risk.
2. No hosted connection, privilege change, migration, secret change, or production smoke test was performed. Any hosted-provider verification or deployment action requires separate explicit authorization.
3. Session revocation linearization was owner-approved and merged in [PR #62](https://github.com/fandyajpo/sap_core/pull/62) (`f8995b2f84a7e34f209e358d55a976a0e8a71be8`). Its exact-session-row revalidation and `FOR SHARE` lock run before tenant GUCs and authorization work; the common protected path and role-assignment transactions use the transaction-bound lock. PR #62 CI run [#42594868667](https://github.com/fandyajpo/sap_core/actions/runs/42594868667) passed all eight jobs. This closes the implementation/CI portion only, not the full session-revocation acceptance item. Real Better Auth HTTP request-first/revocation-first interleavings, fail-closed DB errors, and pool-reuse isolation remain pending; the existing PostgreSQL concurrency test uses a bounded lock timeout and retry, not a complete HTTP sign-out race.
4. Current protected API coverage is limited to the implemented Organization member, Company, Plant, custom-role and role-assignment operations. Future mutation, audit, webhook, scheduled-job, background-job and ERP routes require their own actor attribution, exact-scope authorization and adversarial tests.
5. F-03 is bounded coverage, not a blanket proof of all application tenant isolation or hosted behavior.

**Disposition:** F-01, F-02, F-04 and F-05 implementation findings are closed for the reviewed code paths; F-03 has bounded passing evidence for the implemented API slice. **V04 remains BLOCKED** pending the remaining hosted/production and owner-controlled acceptance decisions. V05–V10 and Phase 1 remain independently blocked. This reconciliation changes no schema, migration, policy, database role, credential, hosted resource or gate state.


## V04 session-revocation linearization — implementation merged; acceptance coverage incomplete

The transaction-bound session-row revalidation and `FOR SHARE` lock were owner-approved and implemented in [PR #62](https://github.com/fandyajpo/sap_core/pull/62), merged as `f8995b2f84a7e34f209e358d55a976a0e8a71be8`. CI run [#42594868667](https://github.com/fandyajpo/sap_core/actions/runs/42594868667) passed all eight jobs, including static and V03 integration. The protected API inventory includes Organization member reads, Company/Plant reads, custom-role list/create/revision, and role-assignment GET/POST.

The implementation and CI evidence do not close the full acceptance item. Remaining evidence: (1) real Better Auth HTTP-cookie/sign-out request-first and revocation-first races with HTTP status and persisted-state assertions; (2) injected lock/query/database failure proving no protected work occurs; and (3) pool reuse proving no session or tenant context leakage. The current PostgreSQL request-first test uses a bounded lock timeout, then retries deletion after the protected transaction commits; it is not an end-to-end HTTP sign-out race. Rollback lock release is covered at PostgreSQL transaction level, but HTTP integration remains outstanding.

V04 remains **BLOCKED**. No hosted database, credentials, schema, migration, database role, or production resource was accessed or changed by PR #63.


## PR #62 session-revocation implementation evidence reconciliation — 2026-11-09

[PR #62](https://github.com/fandyajpo/sap_core/pull/62) is merged at `f8995b2f84a7e34f209e358d55a976a0e8a71be8`; its CI run [#42594868667](https://github.com/fandyajpo/sap_core/actions/runs/42594868667) completed successfully with all eight jobs. The implementation verifies the Better Auth session ID/user ID against the exact `core.session` row, checks expiry using the database clock, and acquires `FOR SHARE` before tenant GUCs, membership/grant reads, or protected work. The lock remains held by the protected transaction. Role-assignment and custom-role transaction adapters use the same lock-bound path.

Better Auth `1.7.17` session shape, sign-out deletion behavior against the same session row, and the mapped Prisma table/column names were inspected for the implementation. PostgreSQL tests cover revoked-before-lock denial, expiry and session/user mismatch denial, row-lock serialization, rollback lock release, and a request-first lock-timeout/retry schedule. The latter is not equivalent to a real HTTP sign-out race.

**Still NOT RUN / incomplete:** end-to-end Better Auth HTTP request-first and revocation-first interleavings with cookie handling and HTTP/database assertions; injected database/lock failure proving fail-closed behavior before protected work; and explicit pool-reuse isolation for the session-lock path. Keep the session-revocation acceptance item open until these are evidenced. V04 remains `BLOCKED`; no gate promotion follows from PR #62 or this documentation reconciliation. No hosted database was accessed or modified.


## PR #72 explicit DENY implementation evidence — 2026-11-10

[PR #72](https://github.com/fandyajpo/sap_core/pull/72) was squash-merged to `main` as `e6bbe5671014a2f4627719e13b997e82b5d05472`. Its PR-head Technical validation run [#42719381938](https://github.com/fandyajpo/sap_core/actions/runs/42719381938), commit `6a470ec96f22f0a60eb25b483231ab1985ae2650`, completed with all 9/9 jobs successful: static, V03 integration, V04 pinned replay, V04 DENY integration, V04 RLS integration, D1, D6, D7, and D8. The V03 HTTP job also executed the DENY HTTP integration suite.

The implementation adds membership-bound exact-scope DENY policy persistence and owner-only administration/history; integrates DENY into the transaction-bound authorization loader; adds append-only audit evidence with a one-way attributable revocation transition; and adds unit, disposable PostgreSQL, and HTTP tests. The audit-denial path excludes anonymous and non-member actors and rate-limits repeated events (10 per actor and 50 per Organization per event type per rolling five minutes). Advisory locks return an integer result supported by Prisma raw-query decoding.

The pinned replay job applied migration 14 (`20261109160000_v04_explicit_deny_policy`) in disposable CI and verified the expected migration history and policy/audit tables. This is not hosted migration evidence.

**Result:** DENY implementation and PR-head disposable CI = PASS. Hosted/production V04 acceptance remains **BLOCKED**: the hosted Prisma Postgres credential was previously observed as a superuser, so RLS must not be represented as protection against arbitrary SQL under that credential. Hosted database access, migration, role/grant changes, deployment, and production smoke tests remain separately gated. No hosted resource was touched by PR #72.


## R01-08 CI gate completeness and current job inventory — 2026-11-11

**Baseline:** `708bbadbcc80f4bf9f3cbbddd103c9d6077ae032` on `transfer/organization-workspace-ui`, plus uncommitted working-tree changes. The change described here is not executed evidence: no test, lint, typecheck or build was run for this record.

**What changed:** `pnpm test:v04-server-boundary` and `pnpm test:v04-integration-safety` were added to the `static` job. Both suites existed but were never executed by CI (audit finding A-03) — a regression in either could have merged unnoticed. Neither opens a database: the safety suite approves its own opt-in and tests URL handling in memory, and the boundary suite reads source text only.

**Script coverage:** all 30 `test:*` scripts in `package.json` now run in one of the ten jobs below. No suite is implemented-but-unexecuted.

| Job | Suites it runs |
|---|---|
| `static` | Prisma validate/generate, lint, typecheck, build, then 18 test steps: `tenant-target-context`, `authorization-policy`, `organization-members-reader`, `v04-transaction-boundary`, `v04-session-revocation:unit`, `v04-role-assignment`, `v04-role-assignment-production`, `v04-role-definition-owner-pre-read`, `v04-deny-policy`, `v04-server-boundary`, `v04-integration-safety`, `client-data`, `data-table`, `organization-members-ui`, `organization-provisioning`, `organization-roles-ui`, `role-assignments-ui`, plus `node --test tests/architecture-boundaries.unit.test.mjs` |
| `v03-integration` | `v03`, `v04-session-revocation:integration`, `v04-session-revocation:http`, `v04-deny-policy:http`, `v04-organization-provisioning:http` |
| `v04-pinned-replay` | migrations 1–8 replay, `d7`, staged migrations 9–15, `d8` |
| `d1-integration` | `d1` |
| `d6-integration` | `d6` |
| `d7-integration` | `d7`, `v04-tenant-guc` |
| `d8-integration` | `d8` |
| `v04-deny-integration` | `v04-deny-policy:integration` |
| `v04-application-adversarial` | `v04-application-adversarial` |
| `v04-rls-integration` | `v04-rls` |

**Notes on this refresh**

1. The two newly wired suites were checked by reading their assertions against the source they inspect, not by running them: the four `v04-server-boundary` assertions match `src/lib/prisma.ts` line 1, `src/lib/scoped-access.ts` lines 1/38/47, and the absence of a `scopedAccessDatabase` export; the `v04-integration-safety` expected messages match `tests/v04-integration-safety.mjs` lines 24, 49, 76, 81, 86, 90, 95 and 126–135. This is a code reading, not a result.
2. Historical per-run job counts recorded earlier in this register ("seven jobs", "all eight jobs", "9/9 jobs") describe the workflow as it stood at those runs. The current workflow has ten jobs; those counts are not stale claims about today's file, and they are left as recorded.
3. `tests/architecture-boundaries.unit.test.mjs` now requires a `server-only` marker on `src/lib/organization-workspace-reader.ts`, so that boundary is enforced rather than assumed.
4. Bounded finding recorded separately, not executed evidence: the workspace bootstrap read resolves to `null` under the non-owner runtime role because it reads outside a transaction without `app.user_id`/`app.organization_id` set — see [V04.7 finding](v04.7-workspace-bootstrap-rls-finding-2026-11-11.md). It changes no V04 state.

**Gate state:** V04 remains `BLOCKED`; V05–V10 and Phase 1 remain `BLOCKED`. R01-08 is `IMPLEMENTED`; the R01-02 drift job, R01-03 concurrency schedules and R01-04…R01-07 remain outstanding.


## PR #92 CI evidence and its two failures — 2026-11-13

**This is executed CI evidence, read from GitHub, not a local run.** Run [#43344185885](https://github.com/fandyajpo/sap_core/actions/runs/43344185885) on PR [#92](https://github.com/fandyajpo/sap_core/pull/92) head `b9d656d`, on branch `feat/organization-workspace-ui`: **2 failed, 8 passed**.

| Job | Result |
|---|---|
| `static` | **FAILED** — `node --test tests/architecture-boundaries.unit.test.mjs`, 5 pass / 1 fail |
| `v03-integration` | **FAILED** — `pnpm test:v03`, 4 pass / 2 fail |
| `d1-integration`, `d6-integration`, `d7-integration`, `d8-integration`, `v04-deny-integration`, `v04-pinned-replay`, `v04-application-adversarial`, `v04-rls-integration` | passed |

### Failure 1 — route present, mapping absent

`organization API routes import their expected protected service` fails with `actual` containing `app/api/organizations/route.ts` and `expected` missing it. The branch has the provisioning route; its `tests/architecture-boundaries.unit.test.mjs` has no mapping entry for it. This is a stale test against changed application shape, not a product defect — and commit `708bbad` adds exactly that mapping, plus the server-only and pure-domain entries.

### Failure 2 — page text changed, assertion not updated

`tests/v03-better-auth.integration.test.mjs:1130` asserts the home page HTML matches `/Authentication is not authorization/`. That branch's home page renders "Access is checked for every workspace" instead, so the assertion fails. The same signal is also why that branch's onboarding form shows an **Organization name input with `maxLength="160"` and a separate "Paste your organization ID" workspace-entry form** — the pre-`name`-column implementation, not the one prepared for transfer.

The transferred implementation deliberately keeps the original `<h2>Authentication is not authorization</h2>` aside (`src/app/page.tsx` line 51), so this assertion still matches there.

### What this means for the transfer branch

- `transfer/organization-workspace-ui` at `708bbad` **has no checks at all**: `.github/workflows/validation.yml` triggers on `pull_request` and `workflow_dispatch` only, and that branch is not PR #92's head. Pushing it alone executes nothing.
- To execute the transferred work in CI, the commit must reach a branch that a pull request tracks (`feat/organization-workspace-ui`) or become the head of its own pull request.
- Those two branch trees have diverged: PR #92's head carries a different, earlier implementation of the same feature (manual Organization ID entry, 120→160 character name, no `name` column). A merge will conflict in `src/app/page.tsx`, `src/app/home.module.css`, the onboarding component and its stylesheet, `validation.yml`, `tests/architecture-boundaries.unit.test.mjs` and `tests/v03-better-auth.integration.test.mjs`.
- No local test, build, lint, typecheck, migration or Prisma command was run for this record; it records CI's own output only.


## First real execution of the transferred work — Vercel Sandbox, 2026-11-13

**This is executed evidence**, not a code reading. Environment: Vercel Sandbox `sap-core-test` (session `sbx_GADYWlhptCArfWuzdpCEry8KtW4R`, region `sin1`, 2 vCPU / 4 GB), a fresh `git clone --depth 1 --branch transfer/organization-workspace-ui` of `fandyajpo/sap_core` at `708bbadbcc80f4bf9f3cbbddd103c9d6077ae032`, Node `v24.23.0`, pnpm `10.20.0`, and PostgreSQL **18.6** created locally on `127.0.0.1:55432` (the sandbox image ships 18, not the pinned 17.6).

| Check | Result |
|---|---|
| `pnpm install --frozen-lockfile` | passed, 510 packages |
| `pnpm db:validate` | passed |
| `pnpm db:generate` | passed, client generated in 250 ms |
| `pnpm typecheck` | **failed** → passed after the `</ul>` fix below |
| `pnpm lint` | **failed** (parse error) → passed, 0 errors, 2 warnings |
| `pnpm build` | passed — 19 routes, including `/api/organizations` and `/organizations/[organizationId]` |
| `node --test tests/architecture-boundaries.unit.test.mjs` | **passed 6/6** — the suite that fails on PR #92 head |
| the 17 database-free unit suites from the `static` job | **passed, 116 tests, 0 failures** |
| `pnpm test:v04-organization-provisioning:http` (fresh database, `pnpm dev`) | **passed 8/8** |
| `pnpm test:v03` (fresh database, `pnpm dev`) | 4 passed, 2 failed — see the SQLSTATE finding below |

The provisioning suite's eight cases all passed against a real Better Auth server and a real database: atomic Organization creation with the caller's initial `ORG_OWNER`, 401 for an unauthenticated caller, rejection of client-supplied identity/tenant/role/unknown fields, malformed JSON without internal detail, a stable 409 for an existing current membership, concurrent provisioning producing exactly one Organization, a revoked session refused, and a cross-tenant target never widening another Organization.

### Bug found and fixed — `organization-shell.tsx` closed `<ol>` with `</ul>`

`src/components/organization-shell/organization-shell.tsx` line 184 closed the breadcrumb `<ol className={styles.breadcrumbList}>` with `</ul>`. That is a hard parse failure: `tsc` reported `TS17002 Expected corresponding JSX closing tag for 'ol'` and `eslint` reported the same at `organization-shell.tsx:184`. Since `pnpm typecheck`, `pnpm lint` and `pnpm build` all run in the `static` job, commit `708bbad` as transferred could never have gone green. It is fixed to `</ol>` in the working tree, and the fix was applied identically inside the sandbox before `typecheck`, `lint` and `build` were re-run.

### Portability finding — RESTRICT raises `23001`, not `23503`

`tests/v03-better-auth.integration.test.mjs` asserted `error?.code === "23503"` for two `ON DELETE RESTRICT` foreign keys. On PostgreSQL **18.6** the delete is blocked with SQLSTATE **23001** (`restrict_violation`) and the message `violates RESTRICT setting of foreign key constraint`, so both assertions failed even though the constraint did exactly what the test wanted. On PostgreSQL **17.6** the same two tests pass — PR #92's `v03-integration` log shows both as ✔ before its unrelated page-text failure. The predicate now accepts `23503` or `23001`, and the reason is recorded in the test. **This widening was applied after the sandbox run and has not been re-executed**, so it is a reasoned fix, not a verified one.

### Environment finding — the suites need `pnpm dev`, not `next start`

Running the built server (`pnpm start`, production mode) made Better Auth rate-limit the suite's signups: every later actor received `429 Too many requests` and the provisioning suite failed on eight tests. CI's `v03-integration` job starts `pnpm dev` (development mode), where the limiter does not trip, so this is an environment mismatch and not a defect in the suite. Run these suites against `pnpm dev`, as CI does.

The first attempt to run the provisioning suite without `V04_ORGANIZATION_PROVISIONING_ALLOW_DISPOSABLE_DB=1` was refused by the shared guard with its opt-in message — the guard working as designed, not a failure.

**Nothing was committed, pushed, merged or applied to the repository by these runs.** The sandbox clone and its database were disposable.
