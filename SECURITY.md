# Security Policy

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's *Report a vulnerability* (private security advisory) on this repository.
Include affected versions, reproduction steps and impact. We aim to acknowledge within 3 working days.

## Scope

In scope: authentication and session handling, RBAC / tenant isolation, secret storage and redaction, SSRF protections in the
outbound engine, webhook signature verification and replay protection, workflow approval and side-effect controls, code
generator validation, prompt-injection handling of untrusted documentation.

Out of scope: vulnerabilities in third-party APIs themselves, issues requiring a compromised admin account or host, and
denial of service through deliberately enormous self-hosted workloads.

## Security model (summary)

- Passwords hashed with bcrypt; JWT sessions bound to server-side session records (revocable); login lockout and rate limits.
- Roles: viewer, developer, admin, owner. Every query is scoped to the caller's organisation.
- API credentials and OAuth tokens are encrypted at rest (Fernet, key from `ENCRYPTION_KEY`), never returned by the API,
  and redacted from request logs, errors and AI prompts.
- Outbound calls: scheme/port allow-list, DNS resolution with every address checked, IP pinning, manual redirect
  re-validation, credential stripping on cross-origin redirects, timeouts and response-size caps. Private networks are blocked
  unless an admin allow-lists a host *and* enables private targets on the connection. Cloud metadata ranges are always blocked.
- Workflows: test mode simulates side effects; live mode runs only an approved, active version (four-eyes approval by default);
  idempotency keys prevent duplicate executions.
- Webhooks: per-provider signature verification, timestamp tolerance, de-duplication, stored rejected events, rotation.
- Generated code is statically validated and never executed by the platform.
- External documentation and LLM output are treated as untrusted; LLM plans are validated against the connector registry.

See `docs/security-model.md` for details.

## Supported versions

Only the latest release on `main` receives security fixes.
