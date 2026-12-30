# Quality Gate Matrix

**Status:** Required gates proposed; none have been run because the repository contains no source code.

| Gate | Required evidence | Release condition |
|---|---|---|
| Formatting/lint | Formatter and linter output | No unreviewed violations |
| Static typing | Type-check report | Agreed strictness threshold met |
| Unit tests | Test report and coverage | Critical logic covered; no failing tests |
| Integration tests | Database/queue/API test report | Core workflows pass |
| Contract tests | API and agent-schema validation | Backward-compatible contracts |
| Security tests | SAST, dependency and secret scans | No unresolved critical/high findings without approved exception |
| Tenant isolation | Cross-tenant negative tests | No unauthorized access |
| Sandbox tests | Escape, resource and network policy tests | Isolation properties demonstrated |
| Reliability | Retry, timeout, cancellation and recovery tests | Bounded and predictable failure behavior |
| Observability | Trace/log/metric verification | Critical workflows diagnosable |
| Accessibility | WCAG 2.2 AA assessment | Documented results and remediation |
| Release provenance | SBOM, build metadata and signed artifacts | Traceable release artifact |

## Required CI sequence

1. Validate formatting and lint.
2. Run type checks.
3. Run unit tests.
4. Run integration and contract tests.
5. Run secret, dependency and static security scans.
6. Build container/artifacts reproducibly.
7. Generate SBOM and provenance metadata.
8. Publish reports; block protected-branch merge on required failures.

## Reporting rule

A gate may be marked **PASS** only when the relevant command or assessment has actually executed and its result is retained. “Configured”, “planned”, or “not run” must never be reported as passing.
