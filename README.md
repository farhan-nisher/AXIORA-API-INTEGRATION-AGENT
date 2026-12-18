<p align="center"><img src="frontend/public/logo.svg" width="72" alt="Axiora logo"></p>

<h1 align="center">Axiora API Integration Agent</h1>

<p align="center">
AI-powered API engineering: understand API documentation, build integrations from natural language, connect services
securely, test and debug APIs, receive webhooks and monitor everything — with human approval before anything has side effects.
</p>

---

## 1. Introduction

Axiora is a self-hosted platform for developers, startups and technical teams that need to connect APIs. Describe what
you want (*"When a Stripe payment succeeds, save it and email the customer through Gmail"*) and ten coordinated agents
produce an integration plan, endpoint and data mapping, authentication requirements, a draft workflow, client code with
tests, and documentation. Workflows are tested in a sandboxed **test mode** that simulates every side effect, and only an
**approved** version can run live.

Axiora does not assume undocumented API behaviour, does not claim a fix was applied unless it was applied and verified,
and labels every connector by its real verification status.

## 2. Features

| Area | What you get |
|---|---|
| **AI Integration Workspace** | 10 agents (request understanding → documentation research → architecture → authentication → code generation → workflow builder → API testing → debugging → security review → documentation), live progress, open questions and assumptions surfaced explicitly |
| **Documentation Analyzer** | OpenAPI 3 / Swagger 2 (JSON, YAML), URLs, PDFs, HTML, text → endpoints, parameters, schemas, auth, pagination, rate limits, webhooks, dependencies, simplified docs, "not documented" list; import as custom provider |
| **Connection Manager** | API key, bearer, basic, OAuth 2.0 (authorization code + PKCE, client credentials, refresh), custom headers, JWT, path token; encrypted secrets, health checks, usage and error history, revoke |
| **Visual Workflow Builder** | React Flow editor with 13 node types (API trigger, webhook trigger, HTTP request, transform, JSON parser, condition, loop, database, AI processing, email, delay, error handler, output), versioning, approval, test/live runs, execution history |
| **Webhooks** | Unique URLs, Stripe/GitHub/Slack/Shopify/HMAC/token signatures, timestamp tolerance, de-duplication, retries with backoff, payload inspection, safe replay, URL rotation |
| **Debugging Agent** | 400/401/403/404/409/422/429/5xx, timeouts, network, invalid JSON, provider errors, schema mismatch → explanation, hypotheses, fix, corrected config/code, safe test procedure; apply & verify |
| **Testing Playground** | Any method/header/query/body, side-effect confirmation, history, test cases with assertions, OpenAPI and JSON-Schema validation |
| **Code Generator** | Python (httpx + pytest), JavaScript and TypeScript (fetch + vitest) with auth, validation, retries, timeouts, logging, docs and tests; static validation; never executed by the server |
| **Monitoring** | Requests, success/failure, error rate, latency, per-provider usage, errors by category, executions, webhook delivery — filter by provider, date, workflow, status, error category |
| **Marketplace** | 18 modular connectors: Google Sheets, Gmail, Google Calendar, Slack, Discord, Telegram, Stripe, PayPal, GitHub, GitLab, Notion, Airtable, HubSpot, Salesforce, Shopify, WordPress, OpenAI, Anthropic — all **beta** (see below) |
| **Admin** | Members and roles, private-network allow-lists, data retention, audit log, platform status |

> **Connector status:** every connector has real endpoint definitions, authentication configuration and mocked tests,
> but none has been verified against the live service by this project yet, so all are marked **beta**. See [docs/connectors.md](docs/connectors.md).

## 3. Screenshots

Not included yet — see [screenshots/README.md](screenshots/README.md). We do not ship mock-up images.

## 4. Architecture

```mermaid
flowchart LR
  UI[Next.js UI] -->|REST + JWT| API[FastAPI]
  UI -->|WebSocket| API
  API --> PG[(PostgreSQL)]
  API -->|queue| R[(Redis)] --> W[Worker]
  API --> AG[10 agents · LangGraph]
  AG -.optional.-> LLM[Ollama / OpenAI / Anthropic]
  API & W --> OUT[SSRF-guarded outbound engine] --> EXT[Third-party APIs]
  EXT -->|signed webhooks| API
```

Details: [docs/architecture.md](docs/architecture.md).

## 5. Tech stack

- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS, Framer Motion, shadcn-style components (cva + tailwind-merge), React Flow (`@xyflow/react`), TanStack Query, Recharts, Zod
- **Backend:** Python, FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic
- **AI:** LangGraph orchestration; OpenAI, Anthropic and Ollama providers (all optional and configurable)
- **Data & infra:** PostgreSQL, Redis (queue + rate limits), Docker, Docker Compose, GitHub Actions

## 6. Project structure

```
axiora-api-integration-agent/
├── backend/            FastAPI app (app/), Alembic migrations, requirements
├── frontend/           Next.js app (app/, components/, services/, __tests__/, e2e/)
├── tests/              Backend test suite (pytest, mocked external APIs)
├── docs/               Architecture, API, security, connectors, guides, roadmap
├── scripts/            setup.sh, dev.sh, test.sh, check_env.py
├── .github/workflows/  CI
├── Dockerfile          Backend/worker image
└── docker-compose.yml  Postgres, Redis, backend, worker, frontend
```

## 7. Installation

```bash
git clone https://github.com/<you>/axiora-api-integration-agent.git && cd axiora-api-integration-agent
cp .env.example .env            # set SECRET_KEY, ENCRYPTION_KEY, POSTGRES_PASSWORD
docker compose up --build       # UI http://localhost:3000 · API http://localhost:8000/api/v1
```

Full guide: [docs/installation.md](docs/installation.md).

## 8. Environment configuration

All settings are documented in [.env.example](.env.example). Required: `SECRET_KEY`, `ENCRYPTION_KEY` (distinct, ≥32 random
characters), `DATABASE_URL`. Optional: Redis/worker mode, SMTP, server-wide OAuth apps, LLM providers, outbound limits.
Validate with `python scripts/check_env.py .env`. Only `NEXT_PUBLIC_API_URL` reaches the browser — never put secrets in
`NEXT_PUBLIC_*` variables.

## 9. Local development

```bash
./scripts/setup.sh   # random keys + dependencies (SQLite, inline worker — no Postgres/Redis needed)
./scripts/dev.sh     # backend :8000 with reload, frontend :3000
```

See [docs/development.md](docs/development.md).

## 10. Docker deployment

`docker compose up -d --build` runs Postgres, Redis, the API (migrations on start), a worker and the frontend; API and
worker containers are non-root, read-only and capability-free. Production checklist: [docs/deployment.md](docs/deployment.md).

## 11. API documentation

REST API under `/api/v1`, interactive OpenAPI docs at `/docs` outside production. Endpoint reference:
[docs/api-documentation.md](docs/api-documentation.md).

## 12. Testing

```bash
pytest                                     # backend: unit, integration, API, auth, workflow, connector, webhook, security
cd frontend && npm test && npm run typecheck && npm run lint
cd frontend && npx playwright test         # E2E against a running stack
```

External APIs are always mocked. Details and coverage map: [docs/testing.md](docs/testing.md).

## 13. Security

Encrypted credentials that never reach the browser or logs, RBAC with organisation isolation, SSRF protection with DNS
pinning and redirect validation, webhook signature verification with replay protection, four-eyes approval before live
side effects, idempotent executions, generated code that is never executed, prompt-injection-aware handling of
documentation, audit logs and data retention. See [docs/security-model.md](docs/security-model.md) and [SECURITY.md](SECURITY.md).

## 14. Roadmap

Phases 1–6 are implemented. Next: live verification of connectors, scheduled triggers, a generic SQL node and an external
security review. Completed and pending items: [docs/roadmap.md](docs/roadmap.md).

## 15. Contributing

Contributions are welcome — read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## 16. License

[MIT](LICENSE) © Axiora API Integration Agent contributors
