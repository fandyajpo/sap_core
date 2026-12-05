# Organization Lifecycle Audit — Implementation Preflight

**Status:** Design preflight only. No owner approval granted for any gate. No schema, migration, service, route or test was written or changed.
**Contract under preflight:** [organization-lifecycle-audit-contract.md](organization-lifecycle-audit-contract.md), §12 approval gates 1–6.
**Companion contract:** [organization-provisioning-concurrency-contract.md](organization-provisioning-concurrency-contract.md) (transaction order, advisory lock namespace).
**Method:** source inspection of the checked-in schema, migrations and documentation. No database was connected to, no SQL was executed, no test or build ran.

---

## 1. Blocking conflict that must be resolved before approval

The provisioning path already committed for transfer (`708bbad`, branch `transfer/organization-workspace-ui`) creates an Organization, an ACTIVE membership and an `ORG_OWNER` assignment in one transaction, and writes **no lifecycle audit record**. There is no `core.organization_lifecycle_audit` table in `prisma/schema.prisma` and no migration creates one.

That is exactly the state the contract §4 forbids: *"An Organization must never be reported as successfully provisioned without its corresponding committed lifecycle audit record."*

Consequence, stated plainly: approving gates 1–3 in this document does not authorize enabling `src/lib/organization-provisioning-service.ts` as shipped. Either

- the audit insertion lands in the same transaction before that path is reachable from the UI, or
- the provisioning path stays unreachable (the landing page and onboarding form are the only callers, and both are in the same unmerged batch).

Any other ordering produces Organizations that exist with no lifecycle evidence — history that cannot be reconstructed afterwards, because the audit contract forbids backfilling.

---

## 2. Gate status summary

| Gate (contract §12) | Status | Decidable now from repository evidence? |
|---|---|---|
| 1 — Final record fields and database types | **PROPOSED, awaiting owner approval** | Yes — precedent `core.tenant_deny_audit_event` fixes types |
| 2 — Foreign-key and historical retention behavior | **PROPOSED, awaiting owner approval** | Yes — 19-FK matrix fixes action policy |
| 3 — Append-only database protection | **PROPOSED, awaiting owner approval** | Yes — trigger pattern exists verbatim |
| 4 — RLS and runtime privilege architecture | **DESIGNABLE, NOT PROVABLE** | Design yes; proof no (no non-owner role in hosted DB) |
| 5 — Atomic provisioning and audit transaction | **DESIGN READY, EVIDENCE BLOCKED** | Order fixed; proof needs disposable PostgreSQL |
| 6 — Disposable PostgreSQL acceptance evidence | **BLOCKED** | No — test execution is not authorized |

Gates 1–3 are decisions the owner can make by reading this document. Gates 4–6 cannot be closed by reading code; they need execution on a disposable target, which is not authorized today.

---

## 3. Gate 1 — proposed record fields and types

Proposal only. Every type below is copied from the closest existing precedent (`core.tenant_deny_audit_event`, migration 14), not invented:

| Contract field | Proposed type | Precedent |
|---|---|---|
| `event_id` | `UUID PRIMARY KEY`, generated server-side | `tenant_deny_audit_event.id` |
| `organization_id` | `UUID NOT NULL` | same table, `organization_id UUID` |
| `actor_user_id` | `TEXT NOT NULL` | `actor_user_id TEXT` → `core.user.id` is `TEXT` |
| `event_type` | enum `core.OrganizationLifecycleEventType`, single value `ORGANIZATION_CREATED` | `core.DenyAuditEventType` |
| `outcome` | enum `core.OrganizationLifecycleOutcome`, single value `SUCCESS` | `core.DenyAuditOutcome` |
| `occurred_at` | `TIMESTAMPTZ(6) NOT NULL DEFAULT CURRENT_TIMESTAMP` | same |
| `correlation_id` | `VARCHAR(128) NULL` — bounded, tracing only | `request_id VARCHAR(128)` |

Two open choices only the owner can settle, because the contract leaves them open and the code cannot answer them:

1. **Enum-per-domain vs shared enum.** The repository uses one enum per domain (`DenyAuditEventType`, `DenyAuditOutcome`). A shared `system.audit_event` is a separate, unapproved item (audit finding A-10). Choosing the domain enum keeps this contract narrow; choosing the shared type silently pre-empts R03-06.
2. **`correlation_id` source.** The contract requires a bounded value but does not say where it comes from. A generated request UUID is available from the API layer; a caller-supplied header is not authorized. Recommendation: server-generated only, never echoed from the client.

Rejected outright by the contract, so not proposed here: client-supplied actor, Organization id, event type, outcome or timestamp.

---

## 4. Gate 2 — proposed foreign keys and retention

**Foreign keys.** All 18 `core` foreign keys in the verified catalog matrix are `RESTRICT`/`RESTRICT`; the only `CASCADE` edge is the V02 control. The proposal therefore adds:

- `organization_id → core.organization(id)` `ON DELETE RESTRICT ON UPDATE RESTRICT`
- `actor_user_id → core.user(id)` `ON DELETE RESTRICT ON UPDATE RESTRICT`

**Evidence that matters, and it is not flattering.** `core.tenant_deny_audit_event.organization_id` currently has **no foreign key at all**: migration 14 declares only `policy_id`, `actor_user_id` and `permission_definition_id` as FKs. So tenant integrity for that audit table rests on application behaviour, not on the database. Copying that omission into the new table would repeat a real weakness; proposing the explicit FK is the opposite of copying the precedent, and that difference must be a conscious approval, not a side effect.

**The retention consequence must be approved as such.** With `ON DELETE RESTRICT`, an Organization that has ever been provisioned can never be hard-deleted — not by an administrator, not by an owner, not by a service role. That is consistent with contract §5 ("foreign-key deletion behavior must not silently erase historical audit evidence") and with the absent deletion feature (C-06 is `MISSING`), but it is irreversible by design and is an owner decision, not an implementation detail.

**Retention.** Indefinite. No TTL, no archival job, no automatic deletion — the contract forbids authorizing one, and nothing in the repository implements one. Any future archival must be a separate approved scope, and must not be expressed as a delete privilege on this table.

---

## 5. Gate 3 — proposed append-only protection

The pattern exists verbatim in migration 14 and should be reused, not reinvented:

```sql
CREATE FUNCTION "core"."protect_organization_lifecycle_audit"()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION 'Organization lifecycle audit events are append-only and cannot be updated or deleted.'
    USING ERRCODE = '55000';
END;
$$;

CREATE TRIGGER "organization_lifecycle_audit_append_only"
  BEFORE UPDATE OR DELETE ON "core"."organization_lifecycle_audit"
  FOR EACH ROW EXECUTE FUNCTION "core"."protect_organization_lifecycle_audit"();
```

Three consequences that must be accepted together, not one at a time:

1. **Acceptance test 7 cannot be written as a cleanup.** Contract §10 item 7 ("runtime role cannot update or delete existing audit records") must be a direct-invocation negative test expecting SQLSTATE `55000`, exactly as the DENY suites already do. A test that tries to delete its own fixture rows will fail at teardown.
2. **Every suite touching this table needs strict disposable-database isolation**, because row cleanup is impossible. That is the same boundary already documented for `tenant_deny_audit_event`, `role_definition_audit` and the three role-assignment tables.
3. **A database trigger is not a privilege boundary.** The runtime role must also hold no `UPDATE`/`DELETE` grant on the table. The contract's §6 requirement that "migration and ownership privileges must never be reused as application runtime privileges" is only meaningful with both controls.

One review point the owner should confirm: `SECURITY DEFINER` must **not** appear on the protection function. A `SECURITY DEFINER` trigger would raise with the definer's privileges and can be circumvented by re-creating the function; the migration-14 precedent is a plain function and should be kept that way.

---

## 6. Gate 4 — RLS: designable, not provable

The new table needs an organization-scoped `SELECT` policy and no `INSERT` policy for the runtime role's convenience. But the runtime non-owner role (`sap_core_runtime`) exists **only in disposable test databases** (matrix row C-31), and the hosted credential is reported as a superuser (A-05, C-30), which bypasses RLS entirely.

Therefore: an RLS policy can be written and tested in a disposable database, and it will still not be evidence of a production boundary. Gate 4 cannot be closed by design work; it stays open until R13-01 (hosted provider decision) or an owner-approved alternative is recorded. The contract's own wording ("Hosted production RLS security remains blocked until the supported provider role architecture is proven or an owner-approved alternative is documented") is the honest state, and nothing in this preflight changes it.

---

## 7. Gate 5 — atomicity: order fixed, proof blocked

The transaction order is already fixed by the concurrency contract (§2) and is not a new decision: the audit insertion is step 10 of the same transaction, before commit. That is implementable as written.

What cannot be claimed today is the *evidence*: contract §10 items 1–6 and 11–12 all require a disposable PostgreSQL run to prove that an audit failure rolls back the Organization, the membership and the assignment, and that no misleading success event survives a failure. Those are runtime assertions, and no test execution is authorized. Status: design ready, evidence blocked.

---

## 8. Recommended approval sequence

1. Owner approves gates 1–3 as written above (or amends the three open choices in §3 and the retention consequence in §4).
2. Migration + append-only trigger + indexes are written as a forward migration; service inserts the audit row inside the existing provisioning transaction.
3. Contract §10 items 1–6 and 11–12 are then proven on a disposable PostgreSQL instance — only with explicit authorization to run migrations and tests.
4. Gate 4 is closed only against a non-superuser runtime role, or explicitly recorded as accepted residual risk.
5. Only after that does enabling the provisioning UI become defensible.

---

## 9. What this preflight did not do

- No file was created besides this document; no schema, migration, service, route, component or test was written or changed.
- No database was connected to; no SQL, test, migration, lint, typecheck or build ran.
- No Git state was changed: no branch, commit, push, stash or reset.
- No gate was approved, and no contract requirement was reinterpreted.
