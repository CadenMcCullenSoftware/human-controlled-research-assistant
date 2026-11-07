# Initial repository layout

Status: proposed, stack-neutral scaffold. No application, model, database, deployment, or security-testing implementation is included. Empty directories are tracked using .gitkeep placeholders.

## Applications
- apps/web: project library, workflows, research views, templates, and private-note interface.
- apps/api: authenticated application API and orchestration.

## Shared modules
- packages/core: shared domain primitives and interfaces.
- packages/knowledge: chronological topics, items, relationships, provenance, duplication links, and restructure events.
- packages/governance: policy evaluation, approval gates, audit records, quarantine, and shutdown interfaces.
- packages/research: source retrieval interfaces, citations, and scoped research reports.
- packages/workflows: projects, ordered steps, reusable templates, and completion state.
- packages/schemas: data contracts and validation schemas.

## Supporting directories
- database/migrations: versioned database changes; database engine remains undecided.
- tests/unit, tests/integration, tests/e2e, tests/security: future automated tests.
- docs/requirements: approved requirements and source specifications.
- docs/architecture: architecture and processing-pipeline documentation.
- docs/decisions: recorded architectural decisions and rationale.
- docs/governance: approval, privacy, retention, and audit policies.
- docs/runbooks: deployment verification, recovery, rollback, and incident procedures.
- infra/deployment: deployment configuration after platform decisions.
- scripts: development and verification utilities.
- tools/security-cli: separately scoped authorized-testing component; no executable tooling is included.

## Boundaries
Human approval remains required for consequential actions. Private notes, credentials, user histories, and runtime audit records must not be committed to the repository. The directory layout does not implement or verify any security or privacy guarantee.

## Pending decisions
Choose the application stack, database, model interface, target hardware, authentication approach, approval sequence, and deployment topology before implementing runnable services.
