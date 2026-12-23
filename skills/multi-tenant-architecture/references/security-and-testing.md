# Multi-Tenant Security, Lifecycle, and Adversarial Testing

Concrete implementation rules and verification tests to eliminate cross-tenant data leaks across every layer of a SaaS stack.

## 1. Trusted Tenant Context Pattern

1. Authenticate the caller (verified JWT signature or server-side session store).
2. Resolve the active `tenant_id` from the verified token claim or by checking the `memberships` table (`WHERE user_id = $1 AND tenant_id = $2 AND status = 'active'`).
3. Attach `{ userId, tenantId, role }` to an immutable request context (for example, `AsyncLocalStorage` in Node.js or Go `context.Context`).
4. Reject requests missing a valid tenant context on all tenant-scoped routes (fail closed, never default to "all tenants" or `NULL` unless the route is explicitly a platform-admin cross-tenant endpoint).

## 2. PostgreSQL Row-Level Security (RLS), Composite Keys, and Pooling

```sql
-- 1. Composite primary/unique keys and composite foreign keys prevent cross-tenant linking
CREATE TABLE projects (
  tenant_id uuid NOT NULL,
  id        uuid NOT NULL,
  slug      text NOT NULL,
  PRIMARY KEY (tenant_id, id),
  UNIQUE (tenant_id, slug) -- never global UNIQUE(slug)
);

CREATE TABLE tasks (
  tenant_id  uuid NOT NULL,
  id         uuid NOT NULL,
  project_id uuid NOT NULL,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id, project_id) REFERENCES projects (tenant_id, id)
);

-- 2. Enable AND force RLS on every tenant-owned table
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects FORCE ROW LEVEL SECURITY;
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks FORCE ROW LEVEL SECURITY;

-- 3. Policy binds reads and writes to the transaction-local setting
CREATE POLICY tenant_isolation ON tasks
  USING (tenant_id = current_setting('app.current_tenant', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant', true)::uuid);
```

### PgBouncer and ORM Transaction Wrapper (Critical)

In transaction-pooled environments (PgBouncer, `pg.Pool`, Prisma, Drizzle, Supabase), calling `SET LOCAL` in one query and `SELECT` in a separate query runs them on different connections and silently breaks isolation. Always wrap `SET LOCAL` and all tenant queries inside one explicit transaction on a single checked-out connection:

```typescript
export async function withTenantTx<T>(
  pool: Pool,
  tenantId: string,
  fn: (client: PoolClient) => Promise<T>,
): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query("SELECT set_config('app.current_tenant', $1, true)", [tenantId]);
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

Critical RLS traps to avoid:
- **Table-owner bypass**: In PostgreSQL, the table owner bypasses RLS unless `FORCE ROW LEVEL SECURITY` is set AND the app connects as a dedicated non-superuser role without `BYPASSRLS`.
- **Session-scoped `SET` leakage**: Never use `SET app.current_tenant = ...` (or `set_config(..., false)`) on pooled connections; Tenant A's setting can persist into Tenant B's request. Always pass `is_local = true` inside an explicit transaction.
- **Fail-closed empty setting**: `current_setting('app.current_tenant', true)` returns `NULL` when unset, and `tenant_id = NULL` evaluates to false (returns 0 rows rather than all rows).
- **Cross-tenant foreign-key linking**: Without a composite `FOREIGN KEY (tenant_id, parent_id)`, Tenant A can insert a valid child row pointing to Tenant B's `parent_id`.

## 3. Subdomain Cookies, Anti-Enumeration, and Observability

- **Host-only subdomain cookies**: When tenants live on subdomains (`tenantA.app.com`, `tenantB.app.com`), omit the `Domain` attribute on `Set-Cookie` (making the cookie host-only with `Secure; HttpOnly; SameSite=Lax`) so Tenant A's session cookie is never sent to Tenant B. In middleware, verify that the subdomain resolves to the same `tenant_id` carried in the verified token.
- **Return `404`, not `403`, on cross-tenant ID misses**: Returning `403 Forbidden` when Tenant A requests Tenant B's resource ID reveals that Tenant B's record exists. Query under tenant scope and return `404 Not Found` whenever a record is absent from the active tenant.
- **Tenant-tagged, PII-redacted logs**: Tag every structured log line and error report with `tenantId` for incident triage, while redacting customer PII (emails, phones, tokens, payload bodies) so shared monitoring tools do not expose cross-tenant data.

## 4. Isolating Non-SQL Surfaces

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

## 5. Tenant Lifecycle Requirements

- **Onboarding**: Idempotent tenant creation (org record, owner membership, default settings, initial quota/plan).
- **Offboarding / Deletion**: Single orchestrated deletion workflow that revokes active sessions/tokens, purges or soft-deletes DB records, deletes `<tenant_id>/*` storage objects, flushes `t:<tenant_id>:*` cache keys, and deletes vector embeddings.

## 6. Mandatory Adversarial Cross-Tenant Test Suite

Ship an automated integration test suite seeded with **Tenant A** (`userA`, `recordA`, `fileA`, `docA`) and **Tenant B** (`userB`, `recordB`, `fileB`, `docB`). Every test below must pass before production release:
1. **Direct IDOR Read & Anti-Enumeration**: `userA` calls `GET /api/records/:recordB_id` -> must return `404` (never `200`, and avoid `403` that leaks existence).
2. **Direct IDOR Write/Delete**: `userA` calls `PATCH` / `DELETE /api/records/:recordB_id` -> must return `404` and leave `recordB` unchanged.
3. **Cross-Tenant Foreign Key Link**: `userA` attempts to create a child row referencing `recordB_id` as parent -> rejected by composite FK and RLS.
4. **Header/Body/Subdomain Spoofing**: `userA` sends `tenantId: tenantB` in JSON body, query param, custom header, or mismatched subdomain -> server rejects it and stays scoped to `tenantA`.
5. **List Leakage**: `userA` calls list/search endpoints -> response contains zero rows belonging to `tenantB`.
6. **Storage Isolation**: `userA` requests download/signed URL for `fileB` -> must return `404`.
7. **Cache Isolation**: `userA` primes a cached endpoint, then `userB` requests the same URL -> `userB` receives only `tenantB` data.
8. **Background Worker Isolation**: Enqueue a job for `tenantA` and verify it only reads/mutates `tenantA` rows and never leaks `tenantB` data in outbound notifications.
9. **AI / Vector Isolation**: `userA` runs semantic search matching exact text from `docB` -> zero results from `tenantB`.
