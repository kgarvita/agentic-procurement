# Product requirements

## Purpose

Build a multi-tenant procurement workspace that orchestrates Source-to-Pay. The platform is the user-facing system; ERP products (starting with ERPNext) remain systems of record behind supported APIs. The platform owns a canonical procurement model and must not depend on ERP schemas.

## Users and tenants

The product serves enterprise customer tenants. Each tenant can have one or more organizations and users. Tenant boundaries apply to all records, searches, background work, documents, audit entries, and integrations. Roles, organization membership, and finer-grained permissions are to be specified before feature implementation.

## Lifecycle scope

1. Purchase requisitions and approvals.
2. Supplier discovery and onboarding.
3. RFQ creation and distribution.
4. Quotation intake and extraction.
5. Technical and commercial comparison.
6. Negotiation and vendor award.
7. Purchase order creation and dispatch.
8. Delivery monitoring and goods receipt.
9. Invoice processing and three-way matching.
10. Payment status and supplier performance analytics.

## Product behavior requirements

- Users work in this platform; ERP synchronization is an integration concern and cannot define the product's domain model.
- Persist workflow state and business history so long-running work can recover after process restarts.
- Show the status, responsible party, and relevant history for requests and approval-driven actions.
- Record agent recommendations, tool/action attempts, approvals, and execution outcomes in an auditable form.
- Use deterministic calculations for money, comparisons, policy evaluation, and authorization. Model output may assist with extraction, interpretation, and recommendations but cannot grant authority.
- Apply configurable approval policies to vendor selection and invoice exceptions. Require human approval for initial RFQs, negotiation emails, purchase order dispatch, and supplier onboarding. Routine delivery reminders may be pre-authorized by explicit policy.
- An approval authorizes only the exact action, parameters, and data version presented. A material change invalidates it and requires another approval.

## Quality attributes

- Multi-tenant isolation and backend-enforced authorization from the first persisted feature.
- Resilient integrations with idempotent operations where supported, retry handling, and visible failure/reconciliation state.
- Provider-independent LLM interface, including local model support.
- Traceable, supportable operations through structured logs and OpenTelemetry; LangSmith may be used for agent tracing where configured.
- Deployable locally with Docker and intended for Azure deployment.
- Accessible, responsive web application; detailed UX and accessibility acceptance criteria are to be agreed during feature planning.

## First milestone acceptance

Milestone 1 establishes repository conventions and a runnable local foundation: Next.js/TypeScript frontend, FastAPI/Python backend, PostgreSQL, SQLAlchemy/Alembic, Docker Compose, tenant and organization primitives, health checks, and initial automated tests. Its exact scope and acceptance checks are proposed in `ROADMAP.md`; no application feature work begins until that proposal is approved.

## Out of scope for the foundation

Full procurement workflows, ERP write synchronization, production identity-provider onboarding, a production Azure deployment, and production-grade agent behavior are later milestones. They require feature-specific contracts and security review before implementation.

## Open product questions

- Which user roles and organization hierarchy are required in the first pilot?
- Does one tenant represent a legal entity, a corporate group, or a customer account that may contain multiple legal entities?
- Which currencies, languages, regional tax rules, and retention/data residency requirements apply to the pilot?
- Which identity provider and user provisioning approach will the pilot use?
- What are the first customer workflows and measurable acceptance outcomes?
