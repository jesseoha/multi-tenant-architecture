# Multi-Tenant Security, Lifecycle, and Adversarial Testing

Concrete implementation rules and verification tests to eliminate cross-tenant data leaks across every layer of a SaaS stack.

## 1. Trusted Tenant Context Pattern

1. Authenticate the caller (verified JWT signature or server-side session store).
2. Resolve the active `tenant_id` from the verified token claim or by checking the `memberships` table (`WHERE user_id = $1 AND tenant_id = $2 AND status = 'active'`).
3. Attach `{ userId, tenantId, role }` to an immutable request context (for example, `AsyncLocalStorage` in Node.js or Go `context.Context`).
4. Reject requests missing a valid tenant context on all tenant-scoped routes (fail closed, never default to "all tenants" or `NULL` unless the route is explicitly a platform-admin cross-tenant endpoint).

## 2. PostgreSQL Row-Level Security (RLS) Pattern

```sql
-- 1. Enable AND force RLS on every tenant-owned table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE ROW LEVEL SECURITY;

-- 2. Policy binds reads and writes to the transaction-local setting
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.current_tenant', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant', true)::uuid);
```

Critical RLS traps to avoid:
- **Table-owner bypass**: In PostgreSQL, the table owner bypasses RLS unless `FORCE ROW LEVEL SECURITY` is set AND the app connects as a non-superuser role without `BYPASSRLS`.
- **Connection-pool leakage**: Never use `SET app.current_tenant = ...` (session-scoped) with pooled connections like PgBouncer or `pg.Pool`; a pooled connection can carry Tenant A's setting into Tenant B's request. Always use `SET LOCAL` inside an explicit transaction (`BEGIN ... COMMIT`) or reset strictly on connection release.
- **Fail-closed empty setting**: Using `current_setting('app.current_tenant', true)` returns `NULL` when unset, and `tenant_id = NULL` evaluates to false (returns 0 rows rather than all rows).

## 3. Isolating Non-SQL Surfaces

- **File & Object Storage (S3 / R2 / GCS)**:
  - Store objects under `<tenant_id>/<entity>/<uuid>`.
  - Never accept a raw client-supplied storage key to sign or stream; look up the attachment record in the tenant-scoped DB first, then generate a short-lived signed URL.
- **Redis & Application Caches**:
  - Enforce a helper `tenantKey(ctx, namespace, id)` -> `t:${ctx.tenantId}:${namespace}:${id}` so raw unprefixed keys cannot be written by accident.
  - Set `Vary: Authorization` or `Cache-Control: private, no-store` on authenticated API responses so edge CDNs never serve Tenant A's JSON to Tenant B.
- **Queues, Cron Jobs & Webhooks**:
  - Require `tenantId` in every job schema (validated with Zod/JSON Schema before enqueueing and before executing).
  - Never run a cron job that loads all tenants' rows into one array and emails/notifies from mixed state; fan out one scoped job per tenant.
  - Verify inbound webhook signatures and map each webhook endpoint/secret to a single `tenant_id`.
- **AI, RAG & Vector Search**:
  - Every chunk/embedding row must carry `tenant_id` as an indexed metadata field.
  - Wrap vector queries in a mandatory tenant-scoped client that injects `{ tenant_id: ctx.tenantId }` before hitting the index. Never let an LLM tool accept `tenant_id` as a model-controlled argument.

## 4. Tenant Lifecycle Requirements

- **Onboarding**: Idempotent tenant creation (org record, owner membership, default settings, initial quota/plan).
- **Offboarding / Deletion**: Single orchestrated deletion workflow that revokes active sessions/tokens, purges or soft-deletes DB records, deletes `<tenant_id>/*` storage objects, flushes `t:<tenant_id>:*` cache keys, and deletes vector embeddings.

## 5. Mandatory Adversarial Cross-Tenant Test Suite

Ship an automated integration test suite seeded with **Tenant A** (`userA`, `recordA`, `fileA`, `docA`) and **Tenant B** (`userB`, `recordB`, `fileB`, `docB`). Every test below must pass before production release:
1. **Direct IDOR Read**: `userA` calls `GET /api/records/:recordB_id` -> must return `404` or `403` (never `200`).
2. **Direct IDOR Write/Delete**: `userA` calls `PATCH` / `DELETE /api/records/:recordB_id` -> must fail and leave `recordB` unchanged.
3. **Header/Body Spoofing**: `userA` sends `tenantId: tenantB` in JSON body, query param, or custom header -> server ignores or rejects it and stays scoped to `tenantA`.
4. **List Leakage**: `userA` calls list/search endpoints -> response contains zero rows belonging to `tenantB`.
5. **Storage Isolation**: `userA` requests download/signed URL for `fileB` -> must return `403`/`404`.
6. **Cache Isolation**: `userA` primes a cached endpoint, then `userB` requests the same URL -> `userB` receives only `tenantB` data.
7. **Background Worker Isolation**: Enqueue a job for `tenantA` and verify it only reads/mutates `tenantA` rows and never leaks `tenantB` data in outbound notifications.
8. **AI / Vector Isolation**: `userA` runs semantic search matching exact text from `docB` -> zero results from `tenantB`.
