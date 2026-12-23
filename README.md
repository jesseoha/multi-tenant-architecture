# multi-tenant-architecture

An Agent Skill for designing, scaling, and auditing production multi-tenant SaaS systems, synthesized from primary architecture literature across Amazon (AWS Well-Architected SaaS Lens and Builders' Library), Google (Cloud Spanner and GKE/gVisor), Microsoft (Azure Architecture Center), Cloudflare (V8 Isolates and Durable Objects), Oracle (Multitenant CDB/PDB), Apple (Private Cloud Compute and CloudKit), and Cisco (ACI/VRF Zero Trust).

Works with Claude Code, Antigravity, Cursor, Codex, and any agent that supports the [Agent Skills](https://agentskills.io) format.

## Install

Install globally across your coding agents with one command:

```bash
npx skills add jesseoha/multi-tenant-architecture -g
```

Or install for a single project:

```bash
npx skills add jesseoha/multi-tenant-architecture
```

## What It Covers

- **Core Architecture Rules (`SKILL.md`)**: Tenant boundary & multi-org membership modeling, trusted server-derived tenant context, database-level enforcement (PostgreSQL RLS), side-channel isolation (storage, caches, queues, AI/RAG vector search), noisy-neighbor containment, and a 6-point audit completion bar.
- **Isolation Models (`references/isolation-models.md`)**: Silo, Pool, and Bridge trade-offs across compute, DB, network, and cryptographic layers (AWS, Google Spanner/GKE, Oracle CDB/PDB, Cloudflare Durable Objects, Apple PCC/CloudKit, Cisco ACI/VRF).
- **Scale and Resilience (`references/scale-and-resilience.md`)**: Tiered throttling, per-tenant queue fairness, Cell-Based Architecture, Azure Deployment Stamps, Shuffle Sharding, Control-Plane vs. Data-Plane static stability, and cost-per-tenant attribution.
- **Security and Adversarial Testing (`references/security-and-testing.md`)**: PostgreSQL RLS pitfalls (table-owner bypass, `SET LOCAL` vs. session pool leaks), tenant-scoped storage/cache/queue/RAG patterns, tenant offboarding, and an 8-case adversarial cross-tenant test suite.

## License

MIT
