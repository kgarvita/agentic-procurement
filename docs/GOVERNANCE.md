# Governance and control requirements

## Approval defaults

| Action | Default control |
| --- | --- |
| Initial RFQ distribution | Human approval required |
| Negotiation email | Human approval required |
| Purchase order dispatch | Human approval required |
| Supplier onboarding | Human approval required |
| Routine delivery reminder | May be pre-authorized by an explicit policy |
| Vendor selection | Configurable approval |
| Invoice exception | Configurable approval |

Policies must be tenant-configurable within platform safety constraints. Approval thresholds, approver eligibility, delegation, separation of duties, escalation, expiry, and emergency handling require product decisions before the relevant feature ships.

## Approval binding

An approval records the tenant, requesting actor/agent, approver, action type, canonical parameters or a stable representation/hash, target record IDs, data version, policy/version, decision, timestamps, and expiry/revocation state. Execution rechecks authorization and verifies the approved payload and data version. Any material change invalidates the approval. Approval is single-purpose and cannot be replayed for a different action.

## Authorization

Authorization is deterministic server-side code and is enforced immediately before execution, including API handlers, workers, workflow activities, and ERP adapter calls. A frontend state, agent plan, model output, or possession of an object ID does not grant access. Tenant and organization scopes are checked on every access path.

## Agent controls and audit

- Agents may recommend or prepare actions but cannot self-approve or weaken policy.
- Record model/provider metadata as available, relevant input references, recommendation, validated action payload, policy result, approval, execution identity, external correlation ID, and outcome.
- Keep sensitive content out of logs where possible; define audit retention and access controls.
- Make retries visible and ensure they do not silently duplicate external effects.
- Provide a human-readable explanation of the action being approved and the data/version it uses.

## Open governance decisions

Define approval roles and thresholds, material-change rules by action type, approval expiry, delegation and separation of duties, audit retention/tamper-evidence, agent trace data retention, and emergency/rollback procedures before implementing approval-backed workflows.
