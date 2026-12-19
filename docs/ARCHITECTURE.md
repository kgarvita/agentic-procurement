# Architecture proposal

## Principles

- Modular monolith first; modules have explicit ownership and communicate through application/domain interfaces.
- Canonical procurement entities and lifecycle states are ERP-independent. ERP-specific mapping and protocol live in connector adapters.
- Do not connect to or modify ERP databases directly. Use supported APIs.
- Enforce tenant scope, permissions, approvals, and audit at the backend execution boundary, including jobs and workflow workers.
- Keep authorization, financial arithmetic, matching rules, and policy decisions deterministic. LLMs produce proposals or extracted data that code validates.
- Persist long-running workflow state and make external operations idempotent/recoverable where possible.

## Proposed initial repository shape

```text
apps/
  api/                 # FastAPI application and Python package
  web/                 # Next.js application
packages/              # Shared contracts/config only when a real need exists
infra/                 # Local and deployment infrastructure
docs/
```

Backend modules should be introduced around domain responsibilities (identity/tenancy, suppliers, requisitions, sourcing, orders, receiving, invoices, integrations, audit), not as separate services. Exact package layout and frontend conventions are implementation decisions for Milestone 1 review.

## Initial technology proposal

- UI/API: Next.js, React, TypeScript; Python/FastAPI.
- Persistence: PostgreSQL; SQLAlchemy and Alembic.
- Tenant foundation: tenant and organization records with tenant IDs on tenant-owned data; use PostgreSQL row-level security only if its operational and connection-pooling implications are tested. Application query scoping remains mandatory.
- Identity: OIDC-compatible integration boundary. Do not build custom password authentication absent an explicit requirement. Development identity behavior must be clearly isolated from production.
- Background work: Celery and Redis are a reasonable initial fit for short asynchronous jobs. They do not provide the durable business workflow guarantees required for approvals and multi-day procurement processes.
- Durable workflows: evaluate Temporal against an equivalent persistent workflow engine before selecting. Compare operational burden, Python support, retry/versioning semantics, human wait states, visibility, local development, and Azure hosting. Do not equate a Celery queue with durable workflow state.
- Agent orchestration: LangGraph within bounded application activities; orchestration does not bypass backend policy or approval checks.
- LLMs: provider/model adapter interface with local and hosted providers; no provider-specific types in canonical domain APIs.
- Documents: Docling plus OCR as needed, behind a document processing interface.
- Observability: OpenTelemetry for traces/metrics/log correlation; LangSmith optional/configurable for agent traces.
- Runtime: Docker Compose locally; Azure target details remain open.

## Trust and execution boundaries

1. Authenticate the caller and resolve tenant and organization membership.
2. Authorize the requested operation using server-side policy and current data.
3. For approval-gated operations, validate an approval bound to a canonical action payload and data version.
4. Execute through a domain service; validate inputs and use deterministic business rules.
5. Record recommendation, action payload/hash, actor or agent identity, approval reference, timestamps, and outcome. Avoid logging secrets or unnecessary sensitive document content.
6. For external effects, use an outbox or equivalent reliable handoff and an idempotency key where the remote API permits it; reconcile uncertain outcomes.

## Data and tenant isolation

Every tenant-owned row must have an explicit tenant association and tenant-scoped unique constraints where appropriate. Organization membership and cross-organization visibility must be deliberate. Tenant context must be propagated into background jobs and workflow activities and revalidated at execution. Tests must attempt cross-tenant reads and writes. Define retention, deletion, backup, and encryption requirements before production data is used.

## Open architecture decisions

- Durable workflow engine after a documented Temporal/equivalent evaluation.
- Tenant boundary granularity and whether PostgreSQL RLS is adopted in addition to application scoping.
- Pilot identity provider, claims mapping, and user provisioning.
- Azure services, networking, secrets, managed PostgreSQL/Redis/workflow hosting, and deployment environments.
- Document/object storage, malware scanning, size limits, retention, and data residency.
- API versioning and external client contract strategy.
- Which background tasks initially justify Redis/Celery versus durable workflow activities.
