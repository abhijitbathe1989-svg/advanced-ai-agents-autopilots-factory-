# Security Threat Model — Initial Baseline

**Status:** Initial design artifact. No repository security implementation has been verified.

## Assets to protect

- Source code, generated artifacts and intellectual property
- User prompts, uploaded files and connected-provider data
- API credentials, model keys, signing keys and deployment secrets
- Tenant data, workflow history and audit records
- Build infrastructure, workers and production environments

## Trust boundaries

1. Browser/desktop client to API
2. API/control plane to queue and database
3. Orchestrator to model providers and external tools
4. Worker/sandbox to generated code and artifacts
5. Tenant boundary and administrative control plane
6. CI/CD pipeline to deployment environment

## Principal threats

| Threat | Required controls |
|---|---|
| Prompt injection / malicious tool instructions | Treat retrieved content as untrusted; tool allowlists; policy checks |
| Generated-code compromise | Isolated ephemeral sandbox; no host mounts; resource limits |
| Secret leakage | Secret manager; redaction; secret scanning; short-lived credentials |
| Cross-tenant data exposure | Tenant-scoped authorization; database policies; negative tests |
| Supply-chain compromise | Pinned dependencies; provenance; SBOM; vulnerability scanning |
| Unauthorized destructive action | Explicit approval, scoped permissions, immutable audit trail |
| Worker/network pivot | Egress denied by default; isolated network; no privileged containers |
| Data exfiltration | Data minimization, egress controls, DLP review and retention limits |
| Account compromise | OIDC/MFA policy, secure sessions, least privilege and revocation |
| Autonomous runaway activity | Budgets, timeouts, concurrency limits, loop detection and kill switch |

## Minimum security requirements before handling real customer data

- Threat model reviewed and maintained.
- OIDC authentication and server-side authorization.
- Tenant isolation tests, including negative cross-tenant tests.
- Secrets never stored in source control or plaintext logs.
- Sandboxed execution with network disabled by default.
- Dependency, container and secret scanning in CI.
- Audit logs for privileged and consequential actions.
- Backup/restore test and incident-response procedure.
- Human approval for production deployment and destructive operations.

## Explicit non-goals for the first slice

Do not grant agents unrestricted shell, browser, cloud-account, payment, or production credentials. Do not treat model output as trusted code or policy. Do not claim compliance certification based solely on this document.
