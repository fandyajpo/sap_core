# Organization Provisioning Concurrency Contract

**Status:** Design decision documented. Implementation remains gated.  
**Scope:** Documentation only. This contract does not authorize implementation, schema changes, migrations, SQL execution, test execution, deployment, or hosted database changes.

This document records the required transaction, locking, and acceptance-test contract for Organization bootstrap. It does not assert that the current implementation satisfies the contract or that the runtime privilege model has been validated.

## 1. Serialization strategy

Organization bootstrap MUST use a PostgreSQL transaction-level advisory lock scoped to the verified Better Auth user ID.

The advisory lock is a concurrency-control mechanism only. It MUST NOT be treated as an authorization check or as a substitute for membership validation.

The lock key MUST use a dedicated Organization Provisioning namespace. It MUST NOT reuse the key derivation or namespace used by role-definition governance locks. The concrete key derivation and advisory-lock function remain subject to implementation review and runtime privilege validation.

The advisory lock MUST be acquired inside the same interactive database transaction as provisioning and MUST remain held until that transaction commits or rolls back.

## 2. Required transaction order

The operation MUST follow this order:

1. Resolve the Better Auth session identity. The actor identity is taken only from the verified session.
2. In the provisioning transaction, revalidate and lock the exact `core.session` row using the approved session-revocation linearization contract in [`v04-session-revocation-linearization-proposal-2026-11-09.md`](v04-session-revocation-linearization-proposal-2026-11-09.md).
3. Acquire the user-scoped Organization Provisioning advisory transaction lock, derived only from the verified session user ID.
4. Check for an existing ACTIVE or SUSPENDED Organization membership.
5. Resolve the SYSTEM / ORGANIZATION / `ORG_OWNER` role and verify that it is enabled and sealed (`permissionsLockedAt` is set).
6. Establish the required transaction-local authorization context.
7. Insert the Organization.
8. Insert the initial ACTIVE Organization membership.
9. Insert the initial `ORG_OWNER` role assignment.
10. Insert the `ORGANIZATION_CREATED` lifecycle audit event.
11. Commit.

All database writes MUST occur in that same transaction. No tenant context may be established before session validation and the required authorization checks in steps 2–5. Any failure, including failure to insert the lifecycle audit event, MUST roll back the entire provisioning operation.

The exact session-row lock contract is the existing approved transaction-bound contract: Better Auth remains the session-verification authority; the exact verified session row is revalidated and locked in the protected transaction; the lock is held through commit or rollback. A missing, expired, revoked, mismatched, or unverifiable session fails closed before tenant context is established.

## 3. Locking and failure behavior

- The Better Auth session row lock MUST be acquired before the advisory lock.
- The advisory lock MUST be derived only from the verified session user ID.
- Different users MUST NOT intentionally share a lock namespace or key derivation. Hash collisions may cause unnecessary serialization but MUST NOT affect authorization decisions.
- Failure to acquire or execute the advisory lock MUST fail closed; provisioning MUST NOT continue without it.
- Transaction rollback and commit MUST release the advisory lock automatically.
- No session-level advisory lock may be used.
- No `core.user FOR UPDATE` lock is required by this contract.
- The advisory lock does not replace the explicit ACTIVE/SUSPENDED membership check, role validation, session-row lock, or any authorization check.

## 4. Runtime privilege validation and unresolved consistency issue

The advisory-lock strategy is not technically validated until a disposable PostgreSQL integration test proves that the intended non-superuser runtime role can execute the selected advisory-lock function. The test MUST use the same runtime-role privilege model intended for production. A superuser or migration-owner connection MUST NOT be used as a substitute. No such validation is claimed by this design document.

Before the runtime privilege contract is considered consistent, reconcile the existing discrepancy between the comments in [`role-assignment-service.ts`](../../src/lib/role-assignment-service.ts) and other services' `FOR SHARE` usage against `core.user`:

- `role-assignment-service.ts` says `FOR SHARE` on `core.user` would require UPDATE privilege and that the tenant runtime role intentionally lacks it; its actor check therefore uses a plain existence read.
- `scoped-access-service.ts` and `role-definition-service.ts` contain `SELECT ... FOR SHARE` reads against `core.user`.

This discrepancy must be resolved by evidence for the actual runtime role and database policies; this contract does not decide which existing comment or behavior is correct.

The current role-definition governance lock in [`role-definition-service.ts`](../../src/lib/role-definition-service.ts) uses `pg_advisory_xact_lock` with `hashtextextended` over a role-family ID. Organization Provisioning MUST use a distinct namespace and key derivation; the governance derivation is not to be reused.

## 5. Required concurrency acceptance tests

The disposable PostgreSQL test plan MUST include all of the following:

1. Two concurrent bootstrap requests for the same user: exactly one Organization is created.
2. Two concurrent bootstrap requests for different users: no shared user-scoped serialization.
3. A second same-user request proceeds to membership validation after the first transaction completes.
4. Session revocation follows the approved session-row locking order.
5. An ACTIVE membership prevents another bootstrap.
6. A SUSPENDED membership prevents another bootstrap.
7. A disabled or unsealed `ORG_OWNER` role prevents bootstrap.
8. Lifecycle audit insertion failure rolls back the Organization, membership, and role assignment.
9. Advisory-lock database failure fails closed.
10. Transaction rollback releases the advisory lock.
11. Transaction-local authorization context does not leak across pooled connections.

Tests MUST assert relevant HTTP outcomes and database state, use bounded timeouts for lock-wait assertions, and run only against disposable PostgreSQL with the intended non-superuser runtime role. Passing these tests is a future acceptance requirement, not a result recorded here.

## 6. Implementation disposition and gate

The implementation gate remains closed until the required approval gates and runtime security blockers are resolved. In particular, the implementation must be brought into conformance with this transaction order and must have disposable-database evidence for the runtime privilege contract and concurrency acceptance tests.

The current repository implementation was inspected while recording this contract. `src/lib/organization-provisioning-service.ts` currently has no user-scoped Organization Provisioning advisory lock, does not verify `permissionsLockedAt`, and does not insert an `ORGANIZATION_CREATED` lifecycle audit event. Those are known gaps against this contract, not approved exceptions. The repository's audit findings record the existing absence of a general audit store as finding A-10 in [`audit-findings.md`](audit-findings.md); resolving the required lifecycle-audit persistence must not be improvised as part of this documentation decision.

This contract does not authorize changes to service or API code, schema, migrations, tests, UI, deployment, or any hosted database. Any such work requires the applicable separate approvals and must preserve the session-revocation linearization order, tenant isolation, and fail-closed authorization behavior.
