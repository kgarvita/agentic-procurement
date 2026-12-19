# Roadmap proposal

This is a sequence for review, not authorization to implement the full roadmap. Plan each feature separately with agreed edge cases, schema/API contracts, tests, permissions, tenant checks, audit behavior, and documentation.

## Milestone 1: platform foundation

**Goal:** a reproducible local development environment and a minimal, secure tenant/organization foundation.

**Proposed work:**

1. Agree repository layout, Python/Node versions, package managers, lint/format/type-check tools, and supported local setup.
2. Add Docker Compose for PostgreSQL and required local services; add health/readiness checks and environment examples without secrets.
3. Add FastAPI app, configuration, structured error handling, liveness/readiness endpoints, and a small SQLAlchemy session lifecycle.
4. Add SQLAlchemy models and Alembic migration for tenant and organization foundations, including explicit constraints and tenant relationship decisions.
5. Add Next.js TypeScript shell with a minimal status/landing view and API connectivity configuration.
6. Add initial automated tests for health, migrations/schema constraints, and tenant isolation primitives; document run commands.

**Proposed acceptance:** clean checkout can start via documented commands; API and web health/status work; database migration upgrades an empty database; tests verify tenant-scoped access and reject invalid organization/tenant relationships; no business workflow or ERP feature is introduced.

**Needs agreement before implementation:** identity stub/boundary, tenant-to-organization cardinality, organization hierarchy, database readiness semantics, test stack, frontend/API local routing, and whether Redis belongs in the first Compose stack.

## Later milestones (sequence subject to discovery)

2. Identity, membership, authorization, and audit foundation: OIDC integration, role/permission model, tenant context propagation, immutable audit events, approval primitives.
3. Requisitions: canonical requisition model, submission, deterministic policy evaluation, approval workflow, UI journey.
4. Suppliers: discovery/import, onboarding records and approval, duplicate resolution, supplier identity and contact controls.
5. Sourcing: RFQ drafting and approval, distribution adapters, quotation intake and document extraction.
6. Evaluation and award: normalized quotes, deterministic commercial calculations, technical review, configurable award approvals, negotiation approval.
7. Purchase orders: canonical PO and ERPNext adapter, approval-bound dispatch, idempotency and reconciliation.
8. Fulfillment: delivery tracking, authorized reminders, receipt and discrepancy handling.
9. Invoices and payments: extraction, deterministic three-way matching, exception policy, ERP payment status synchronization.
10. Analytics and hardening: supplier performance, operational reporting, load/security/recovery testing, Azure production readiness.

Each milestone should be decomposed into small vertical slices. Ordering may change after pilot priorities and ERP capability mapping are known.
