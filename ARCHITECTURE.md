# Target Architecture — Advanced AI Agents Autopilots Factory

**Status:** Proposed target architecture; not implemented or verified in this repository.

## Architectural principles

- Model-agnostic AI provider gateway; no provider lock-in.
- Explicit orchestration and typed contracts between agents.
- Human approval for consequential actions: external publication, production deployment, destructive operations, financial actions, and access-control changes.
- Least privilege, tenant isolation, auditable decisions, reproducible builds.
- Generated code is untrusted until reviewed, tested, scanned, and explicitly approved.
- Graceful degradation and bounded retries; no unbounded autonomous loops.

## Logical components

1. **Experience layer:** Next.js/React web console, desktop client, developer API.
2. **API layer:** Python, FastAPI, Pydantic; authentication, authorization, tenant context, request validation and rate limits.
3. **Control plane:** workflow definitions, agent registry, policy engine, approvals, task state machine and event ledger.
4. **Agent runtime:** planner/executor, specialist agents, tool adapters, model gateway, evaluation and RAG services.
5. **Execution plane:** isolated ephemeral workers; no direct host access; network egress denied by default; resource/time limits.
6. **Data layer:** PostgreSQL, object storage, Redis for ephemeral queues/cache; migrations and tenant-aware access policies.
7. **Operations layer:** OpenTelemetry, structured logs, metrics, traces, audit events, alerting, backup and recovery.

## Initial technology direction

- Backend: Python + FastAPI + Pydantic
- Frontend: Next.js + React + TypeScript
- Persistence: PostgreSQL + SQLAlchemy + Alembic
- Queue: Celery + Redis (or a separately evaluated durable workflow engine)
- Packaging: Docker; Kubernetes only when operational scale justifies it
- Identity: OIDC/OAuth2, RBAC and tenant isolation
- Observability: OpenTelemetry
- CI: GitHub Actions

These are recommendations, not a statement about existing repository contents.

## First vertical slice

Deliver one auditable workflow:

**User request → validated requirements → plan → code proposal → review → isolated tests → human approval → downloadable artifact**

Initially, do not allow autonomous production deployment, arbitrary network access, or direct execution on the API host.

## Key architecture decisions to record

Create ADRs before committing to:
- workflow engine and durable state model;
- model/provider abstraction and data-retention policy;
- tenant isolation and authorization boundaries;
- sandbox technology and network policy;
- artifact storage, retention and provenance;
- deployment topology and disaster recovery.
