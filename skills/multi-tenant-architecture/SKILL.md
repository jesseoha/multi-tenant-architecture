---
name: multi-tenant-architecture
description: "Production multi-tenant SaaS architecture and audit rules synthesized from AWS SaaS Lens and Builders' Library, Google Cloud Spanner and GKE, Azure Architecture Center, Cloudflare Durable Objects, Oracle Multitenant, Apple Private Cloud Compute, and Cisco Zero Trust. Use when designing, scaling, or auditing multi-tenant systems, Row-Level Security (RLS), tenant isolation, noisy-neighbor defenses, cell/stamp scaling, caches, queues, file storage, or AI/RAG retrieval boundaries."
---

# Multi-Tenant Architecture

Engineering reference for designing, reviewing, and hardening multi-tenant applications. Synthesizes production patterns from Amazon (AWS SaaS Lens and Builders' Library), Google (Spanner and GKE), Microsoft (Azure Architecture Center), Cloudflare (V8 Isolates and Durable Objects), Oracle (CDB/PDB), Apple (Private Cloud Compute), and Cisco (VRF/Zero Trust).

Adding a `tenant_id` column makes an app look multi-tenant while leaving cross-tenant leaks across APIs, caches, storage, queues, and AI search. Apply every rule below when designing or auditing a multi-tenant codebase; treat any gap as a concrete finding.

## Progressive Disclosure References

Read the matching reference file when the task enters that area:
- [`references/isolation-models.md`](references/isolation-models.md): Choosing between Silo, Pool, and Bridge isolation across compute, database, network, and cryptographic layers (AWS, Google, Oracle, Cloudflare, Apple, Cisco).
- [`references/scale-and-resilience.md`](references/scale-and-resilience.md): Noisy-neighbor defenses, Cell-Based Architecture, Azure Deployment Stamps, Shuffle Sharding, and Control-Plane vs. Data-Plane static stability.
- [`references/security-and-testing.md`](references/security-and-testing.md): Request-scoped tenant context, PostgreSQL RLS mechanics, storage/cache/queue/AI-RAG isolation, tenant lifecycle, and mandatory adversarial cross-tenant test cases.

## 1. Define the Tenant and Isolation Model First

- **Explicit tenant boundary**: Name what a tenant is (organization, company, workspace, city, dealer) before designing tables, routes, or billing.
- **Model memberships separately**: Support many-to-many user-to-tenant memberships where a single user can hold different roles in different tenants (for example, admin in Tenant A, viewer in Tenant B). Never store one global role on the user record alone.
- **Pick Silo, Pool, or Bridge per layer**: Isolation is a spectrum, not binary. Most SaaS apps start with **Pool** (shared app + shared DB with RLS) and move to **Bridge** (shared app + dedicated DB/stamp or enterprise silo) as compliance or noisy-neighbor demands grow. See `references/isolation-models.md`.

## 2. Never Trust Client-Supplied Tenant Context

- **Derive tenant from verified identity**: Extract the active `tenant_id` only from a cryptographically verified token or server-side session membership check. Ignore or reject client-supplied `tenant_id` values in request bodies, query strings, or headers unless verified against the caller's membership list.
- **Scope authorization to the active tenant**: Evaluate every permission check as `(user, active_tenant, permission)`, never as a global role.
- **Prevent IDOR and existence leaks by construction**: Fetch and mutate records by `(id, tenant_id)` or under an active database RLS session, never by bare `id` alone. Return `404 Not Found` (not `403 Forbidden`) when a lookup misses the active tenant so callers cannot enumerate whether another tenant's ID exists.
- **Isolate subdomain cookies**: On subdomain-based tenancy (`a.app.com`, `b.app.com`), set host-only cookies (omit `Domain`) and verify that the request host matches the verified token's `tenant_id`.

## 3. Enforce Isolation at the Data Layer (Defense in Depth)

- **Database safety net**: Never rely on engineers remembering `WHERE tenant_id = ?` on every query. Use PostgreSQL Row-Level Security (RLS) bound to a single transaction via `SET LOCAL app.current_tenant = ...`, or separate schemas/databases (Oracle PDB, Cloudflare Durable Objects SQLite, Spanner interleaved tables or per-tenant DBs).
- **Composite keys and tenant-scoped uniqueness**: Define composite foreign keys `(tenant_id, parent_id)` so Tenant A cannot link a child row to Tenant B's parent ID, and scope `UNIQUE` constraints to `(tenant_id, column)` so tenants never collide on slugs, SKUs, or role names.
- **Avoid global admin bypasses on request paths**: Run web request queries under a non-owner database role without `BYPASSRLS` so RLS policies actually execute. Reserve owner/bypass roles strictly for migrations and system retention sweeps.

## 4. Isolate Every Side-Channel (Where AI-Built Apps Leak)

Multi-tenancy breaks outside the primary SQL database more often than inside it. Audit all four side-channels:
1. **Object and file storage**: Storage keys and signed URLs do not enforce ownership automatically. Prefix keys with `<tenant_id>/...` and verify tenant ownership in the API before issuing signed URLs or streaming bytes.
2. **Shared caches (Redis, CDN, in-memory)**: Namespace every cache key with `<tenant_id>:<resource>:<id>`. Never cache tenant-specific HTTP responses on a shared CDN without a verified tenant key or `Cache-Control: private`.
3. **Background jobs, queues, and webhooks**: Pass `tenant_id` explicitly in every job payload and re-establish tenant context inside the worker before touching the database, sending emails, or firing webhooks.
4. **AI, RAG, and vector search**: Store `tenant_id` in vector metadata and enforce mandatory metadata filtering on every retrieval query and tool call so semantic search can never pull documents from another tenant.

## 5. Contain Blast Radius and Noisy Neighbors

- **Per-tenant rate limiting and quotas**: Key rate limits on verified `tenant_id` (and `user_id`), never IP alone (carrier NAT collapses honest users into one bucket while letting one tenant starve others).
- **Separate Control Plane from Data Plane (static stability)**: Onboarding, billing, and configuration changes live in the control plane; steady-state tenant traffic lives in the data plane. A control-plane outage must never take down the data plane.
- **Scale by Stamps or Cells before monoliths break**: When one shared pool hits DB or blast-radius limits, partition tenants into fixed-size Cells / Deployment Stamps (and use Shuffle Sharding for shared worker/routing fleets). See `references/scale-and-resilience.md`.

## 6. Tenant Lifecycle and Adversarial Verification

- **Design onboarding and offboarding from day one**: Provisioning, tier upgrades (Pool -> Bridge/Silo), data export, and complete deletion (DB rows, S3 objects, Redis keys, vector embeddings, backups/retention) must be automated per tenant.
- **Prove isolation with adversarial tests**: Ship automated tests where Tenant A explicitly attempts to read, update, delete, download files, hit cached endpoints, trigger jobs, and query AI search against Tenant B's IDs. Every attempt must fail closed. See `references/security-and-testing.md`.

## Audit Checklist (Completion Bar)

When auditing a multi-tenant repo, inspect every boundary below and report file-and-line findings with fixes:
1. Tenant entity, multi-org membership model, and Silo/Pool/Bridge choice documented and consistent.
2. Tenant context derived strictly from verified auth tokens/sessions (zero client-trusted `tenant_id`).
3. Database-layer isolation enforced (RLS under non-owner role inside single-transaction `SET LOCAL`, composite foreign keys, tenant-scoped unique constraints, zero bare-ID queries).
4. File storage, Redis/HTTP caches, background queues/cron jobs, subdomain cookies, and AI/vector search all strictly tenant-scoped.
5. Per-tenant rate limiting/quotas, `404` anti-enumeration on cross-tenant lookups, and control-plane vs. data-plane separation in place.
6. Automated cross-tenant negative tests passing across API, storage, cache, and background workers.
