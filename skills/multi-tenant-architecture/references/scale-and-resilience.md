# Scale, Noisy Neighbors, and Blast-Radius Containment

Patterns from the Amazon Builders' Library, Azure Architecture Center, Oracle Resource Manager, and high-reliability fleet architectures for keeping one tenant's spike or failure from degrading the rest of the system.

## 1. Noisy-Neighbor Defenses (Layered)

Apply defenses at every shared bottleneck, not just the HTTP edge:
1. **Tiered API Rate Limiting**: Key limits on verified `tenant_id` (plus `user_id`), never IP alone. Return `429 Too Many Requests` with `Retry-After` and expose quota headers.
2. **Per-Tenant Concurrency & Queue Fairness**: In shared job queues (BullMQ, SQS, RabbitMQ), prevent one tenant dumping 50,000 jobs from starving others. Use per-tenant fair queuing, max active jobs per tenant, or separate priority lanes by plan tier.
3. **Database Query & Resource Guardrails**: Enforce statement timeouts (`statement_timeout`), connection-pool caps per tenant or tier, and engine-level I/O/CPU quotas (such as Oracle Resource Manager per PDB or read replicas for heavy analytics tenants).
4. **Tiered Graduation (Pool -> Bridge/Silo)**: Monitor per-tenant CPU, I/O, and storage consumption. Graduate chronic heavy hitters onto dedicated stamps or silos (ideally aligned with Enterprise pricing tiers).

## 2. Cell-Based Architecture & Azure Deployment Stamps

Instead of scaling one giant monolithic cluster forever:
- **Define a fixed-size Cell / Stamp**: A self-contained unit containing compute, database, cache, and queue capacity sized for a bounded number of tenants (for example, 500 SMB tenants or 1 Enterprise tenant).
- **Scale by adding cells**: Load-test one cell thoroughly; scale horizontally by stamping out identical copies rather than re-architecting a monolith.
- **Contain blast radius**: A bad deploy, poison-pill request, or database failure inside Cell 3 affects only Cell 3's tenants. Deploy changes in waves (canary cell -> 10% -> 50% -> 100%).
- **Thin routing layer**: Route incoming requests to the tenant's assigned cell via a fast, cached lookup table (tenant ID -> cell endpoint) at the edge/gateway.

## 3. Shuffle Sharding (Combinatorial Isolation)

Popularized by AWS (Route 53, SQS) for shared worker fleets, DNS, and routing tiers:
- Rather than assigning a tenant to 1 shared shard (where 1 bad tenant hits 100% of peers on that shard), assign each tenant to a unique combination of `k` nodes out of `N` total nodes (for example, 2 of 8 workers).
- With 8 workers and 2 per tenant, there are `C(8,2) = 28` distinct virtual shards. If Tenant A saturates both of its workers, another tenant only loses both workers if it shares the exact same pair (1 in 28 chance); all other tenants still have at least one healthy worker.

## 4. Control Plane vs. Data Plane (Static Stability)

A core reliability rule from AWS Builders' Library and high-availability fleet systems:
- **Data Plane**: Serves live customer requests using local or cached routing/auth state. Must be simple, deterministic, and horizontally scalable.
- **Control Plane**: Handles tenant onboarding, plan changes, billing, cell placement, and config pushes. Naturally more complex and more likely to fail during deploys.
- **Static Stability Rule**: The data plane must keep serving all existing tenants uninterrupted even if the control plane goes completely offline. Never make a synchronous control-plane RPC inside the hot request path.

## 5. Cost-Per-Tenant Attribution

Track compute time, database queries, storage bytes, and external API/LLM token usage tagged by `tenant_id` in telemetry. Without per-tenant metering, you cannot detect unprofitable tenants, price tiers accurately, or spot silent abuse.
