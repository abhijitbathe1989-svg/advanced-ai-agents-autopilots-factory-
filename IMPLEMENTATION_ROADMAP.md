# Implementation Roadmap

**Status:** Proposed roadmap based on an empty repository baseline. Estimates are planning aids, not delivery guarantees.

## Phase 0 — Repository baseline
- [x] Verify repository metadata, contents, branches and commits.
- [x] Record that the repository is empty.
- [x] Capture architecture, security and quality baselines.
- [ ] Import the existing project source archive, if one exists.

## Phase 1 — Engineering foundation
- Establish Python package structure and FastAPI application.
- Add configuration validation, structured errors and health endpoints.
- Add PostgreSQL schema, Alembic migrations and tenant context.
- Add linting, formatting, typing and test configuration.
- Add CI checks and secret/dependency scanning.

## Phase 2 — Secure workflow core
- Implement task state machine, workflow persistence and event history.
- Add model gateway, typed agent contracts and provider timeouts.
- Add policy evaluation and human approval checkpoints.
- Add idempotency, bounded retries and cancellation.

## Phase 3 — Software Engineering department MVP
- Requirements analyst, architect, planner, coder, reviewer and refactorer agents.
- Artifact manifests and path validation.
- Code proposal workflow with diff review.
- Language-specific test adapters, starting with Python and TypeScript.
- No automatic production deployment.

## Phase 4 — Isolated execution and QA
- Ephemeral sandbox workers, non-root execution and resource limits.
- Network disabled by default; explicit allowlists only.
- Unit, integration, security and regression test suites.
- Artifact provenance and reproducible test reports.

## Phase 5 — Product experience
- Web dashboard, project/workflow views and approval inbox.
- Authentication, RBAC, tenant administration and usage limits.
- Developer API and desktop-client feasibility assessment.

## Phase 6 — Expansion
- Add departments incrementally based on validated customer workflows.
- Multimodal input, RAG, analytics and integrations behind policy controls.
- Add billing only after pricing, metering and unit economics are validated.

## Release gates

A phase is complete only when its acceptance criteria are implemented, tests have actually run, results are recorded, security review is completed where relevant, and documentation matches shipped behavior.
