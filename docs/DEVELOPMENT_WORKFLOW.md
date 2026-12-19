# Development workflow

## Feature cycle

For each feature, work in a small reviewable slice:

1. Clarify user outcomes, edge cases, roles, tenant scope, and failure/recovery behavior.
2. Propose and review schema changes and API contracts before implementation.
3. Implement backend rules and persistence, including authorization, tenant isolation, approval checks, and audit behavior.
4. Add unit and integration tests for normal cases, validation failures, retries, permission denials, and cross-tenant access.
5. Implement the frontend journey against the agreed contract.
6. Verify the complete journey and authorization behavior.
7. Add error handling, operational notes, and documentation.
8. Summarize changed files, migration implications, test commands/results, and known limits for review.

## Change practices

- Prefer vertical slices that can be reviewed independently. Avoid implementing the full roadmap in one change.
- Keep migrations explicit and reversible where practical; review generated SQL and constraints.
- Do not put ERP-specific behavior in canonical domain models or frontend code.
- Do not let an LLM decide access, approval, arithmetic, or policy outcomes.
- Keep secrets out of the repository. Commit only safe `.env.example` values and document required local configuration.
- Add dependencies only with a clear feature need and a short rationale.
- Update docs when a reviewed decision changes. Surface unresolved decisions rather than inventing requirements.

## Local development and checks

Milestone 1 will define exact runtime versions, setup commands, formatter/linter/type-checker, test commands, migration commands, and Compose services. Until those are established, do not assume commands or tool versions. Code changes should report the checks actually run and their outcomes; do not claim unrun checks passed.

## Review checklist

- Does the change preserve the modular monolith and canonical ERP-independent model?
- Are tenant context and authorization enforced in all execution paths, including jobs?
- Are external effects approval-gated as required and safe under retry?
- Are material data changes tied to approval invalidation?
- Are deterministic rules used for money, policy, and authorization?
- Are audit events useful without exposing credentials or unnecessary sensitive data?
- Are migrations, tests, docs, and failure behavior included in the slice?
