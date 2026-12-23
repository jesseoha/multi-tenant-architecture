# Multi-Tenant Isolation Models (Industry Reference)

Isolation is a continuous spectrum across compute, data, networking, and cryptography. Choose the model per tier based on threat model, compliance, and unit economics.

## 1. The Core Spectrum (AWS SaaS Lens & Azure Architecture Center)

| Model | How It Works | Strengths | Trade-offs | Typical Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Pool** | Tenants share compute, DB, cache, and storage; separated logically by `tenant_id` + RLS. | Highest margin, simplest deploys, instant onboarding. | Highest risk of IDOR leaks and noisy-neighbor contention. | Early-stage, SMB, high-volume self-serve SaaS. |
| **Bridge** | Shared stateless compute/edge; isolated data stores or dedicated worker pools for selected tiers. | Balances unit economics with enterprise isolation tiers. | Requires tenant-aware routing and connection management. | Growth SaaS with Free/Pro (Pool) + Enterprise (Silo) tiers. |
| **Silo** | Dedicated stack (DB, compute, VPC/stamp) per tenant managed by one unified control plane. | Strongest compliance, trivial noisy-neighbor containment, per-tenant backup/restore. | Higher baseline cost and fleet-wide migration orchestration. | Regulated enterprise, healthcare, finance, sovereign data. |

Note from AWS SaaS Lens: A Silo deployment is still SaaS only when every silo is provisioned, upgraded, and monitored through one shared control plane (never per-customer code forks).

## 2. Database-Layer Patterns

- **PostgreSQL Shared Schema + Row-Level Security (RLS)**: Every tenant-owned table includes `tenant_id NOT NULL` (indexed as the leading key). A non-owner app role executes queries inside a transaction that sets `SET LOCAL app.current_tenant = '<verified_id>'`. Acts as a mandatory safety net if application code omits a `WHERE` clause.
- **Google Cloud Spanner (Interleaved Tables vs. Database-per-Tenant)**:
  - *Interleaved tables*: Physically co-locate child rows (`Orders`, `Items`) under their parent `Tenants` row via shared primary-key prefix (`TenantId`). Preserves fast local joins and strong consistency across thousands of tenants while preventing cross-tenant scan bleed.
  - *Database-per-tenant*: Separate Spanner databases inside one instance for clean isolation and independent backup/restore, subject to per-instance database limits.
- **Oracle Multitenant (CDB / PDB)**: Multiple Pluggable Databases (PDBs) run inside one Container Database (CDB), sharing SGA memory and background processes while isolating schemas, data dictionaries, undo spaces, and backups. **Oracle Resource Manager** enforces strict CPU, memory, and I/O (IOPS/MBps) ceilings per PDB so heavy tenants cannot starve peers.

## 3. Compute-Layer Isolation

- **Soft vs. Hard Multi-Tenancy (Google GKE)**:
  - *Soft tenancy* (trusted internal teams): Kubernetes Namespaces, RBAC, ResourceQuotas, and NetworkPolicies on a shared host Linux kernel. Insufficient for untrusted external code due to kernel container-escape surface.
  - *Hard tenancy* (untrusted workloads): Dedicated clusters or **gVisor (GKE Sandbox)**, which intercepts Linux syscalls in a user-space kernel (Sentry) per pod so container escapes cannot reach the host kernel.
- **Cloudflare V8 Isolates and Durable Objects**:
  - Replaces heavy containers/VMs with sandboxed V8 memory isolates packed densely on shared edge hardware.
  - Each **Durable Object** pairs a globally unique tenant/entity ID with single-threaded execution and its own embedded **SQLite** database, giving Silo-grade data isolation at Pool-grade compute density.

## 4. Network & Cryptographic Isolation

- **Cisco ACI & VRF Zero Trust (Network Plane)**: Virtual Routing and Forwarding (VRF) and VXLAN segment routing tables per tenant on shared fabric hardware. Endpoint Groups (EPGs) enforce default-deny microsegmentation; cross-boundary traffic requires explicit policy contracts.
- **Apple Private Cloud Compute & CloudKit (Cryptographic / Zero-Operator-Trust)**:
  - *CloudKit scopes*: Strictly separates data into Public, Private (per-user encrypted), and Shared databases.
  - *Private Cloud Compute (PCC)*: Stateless compute inside hardware-rooted Secure Enclaves with ephemeral per-request encryption and public remote attestation. Even cloud operators have zero runtime access to inspect tenant payloads or logs.
