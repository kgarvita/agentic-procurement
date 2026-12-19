# Repository guidance

- Keep the initial product as a modular monolith. Keep ERP-specific behavior in adapters and use supported ERP APIs.
- Enforce tenant scope, permissions, approval checks, and audit recording in backend execution paths.
- Use deterministic code for authorization, policy decisions, and financial calculations; use models for interpretation and recommendations.
- Keep external and transactional actions behind configurable approval rules. Bind approvals to the action, parameters, and data version.
- Make durable business workflows restart-safe, retryable, recoverable, and auditable.
- Work feature by feature. Before each feature, agree on edge cases, data/API contracts, and tests; document operational and security behavior.
- Prefer small, reviewable changes and avoid dependencies without a clear need. Do not implement roadmap items before they are approved.
- Run the relevant automated checks for code changes and report the exact commands and outcomes.

See `docs/` for product scope, architecture, governance, integration, roadmap, and development workflow.
