# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning: [SemVer](https://semver.org/).

## [1.0.0] — 2026-12-18

### Added
- AI Integration Workspace with a 10-agent pipeline (LangGraph with a built-in fallback) that turns natural language into an architecture, endpoint and data mapping, authentication requirements, a draft workflow, code, tests and documentation.
- API Documentation Analyzer for OpenAPI 3 / Swagger 2 (JSON/YAML), URLs, PDFs, HTML and text, with explicit "unknowns" and import as custom provider.
- Connection manager with encrypted secrets and seven authentication types including OAuth 2.0 (PKCE) and JWT.
- SSRF-guarded outbound engine (DNS pinning, redirect re-validation, size/time limits, private-network allow-lists).
- 18 marketplace connectors (beta) plus custom APIs.
- Visual workflow builder (React Flow) with 13 node types, versioning, approvals, test/live modes and idempotent executions.
- Webhook manager with Stripe/GitHub/Slack/Shopify/HMAC/token signatures, replay protection, de-duplication, retries and safe replay.
- Debugging workspace with deterministic diagnoses and verified fix application.
- API testing playground with history, test cases, assertions and OpenAPI/JSON-Schema validation.
- Code generator for Python, JavaScript and TypeScript with unit tests and static validation.
- Monitoring dashboard, execution history, documentation center, user settings, admin dashboard and audit log.
- Data retention per organisation.
- Docker Compose stack (Postgres, Redis, API, worker, frontend), GitHub Actions CI with dependency audits and secret scanning.
