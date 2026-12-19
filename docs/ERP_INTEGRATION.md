# ERP integration principles

## Boundary

ERPNext is the first connector, not the product architecture. The platform maintains a canonical procurement model. All ERP-specific schemas, field names, workflow quirks, authentication, rate limits, and API versions stay inside an adapter. Never access or manipulate an ERP database directly; interact through supported APIs.

## Adapter responsibilities

- Translate between canonical IDs/types and ERP identifiers/documents.
- Authenticate through supported mechanisms and protect/rotate credentials through deployment secrets management.
- Validate remote responses and map errors into stable platform error categories.
- Apply timeouts, bounded retries, rate limits, and idempotency/reconciliation strategies appropriate to each endpoint.
- Track synchronization state, source, remote identifier, last attempt/result, and conflicts without making ERP schemas the canonical record.
- Expose capability differences explicitly; do not assume every ERP supports the same operation or semantics.

## Data ownership proposal

The platform owns its workflow state, approvals, audit history, canonical supplier/request/sourcing records, and orchestration state. The connected ERP may remain authoritative for configured accounting, inventory, vendor master, purchase order, goods receipt, invoice, and payment records. Per entity and field, ownership and synchronization direction must be agreed with the customer; do not infer it from the connector.

## Integration flow

1. A domain service validates the canonical operation and authorization.
2. Approval policy is checked against the exact action and data version where applicable.
3. A durable handoff records the intended external effect and idempotency key.
4. An adapter calls the supported ERP API and maps the response.
5. The platform records outcome and remote references; uncertain/partial failures enter a retry or reconciliation path with audit history.

## ERPNext first connector discovery

Before implementation, confirm the supported ERPNext version and hosting model, enabled APIs, authentication method, required modules/customizations, rate limits, sandbox availability, and which objects the pilot will synchronize. Document field mappings and ownership for each approved vertical slice. No direct database integration is permitted.

## Future connectors

Add SAP, Oracle, and Microsoft Dynamics as separate adapters over stable domain/application contracts. Do not add ERP-specific fields to canonical entities unless they represent a real cross-ERP concept; retain connector-specific metadata in an isolated mapping area with clear lifecycle and validation.
