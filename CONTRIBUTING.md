# Contributing to Axiora API Integration Agent

Thanks for helping! This project handles credentials and calls third-party APIs on users' behalf, so the bar for safety is high.

## Ground rules

- **Never commit secrets.** Use `.env` (git-ignored) and placeholders in examples. CI runs gitleaks on every push.
- **Tests never call real APIs.** Use `tests/helpers.py` (`Router`, `fake_resolver`, `resp`) to mock outbound HTTP and DNS.
  Use clearly fake data (`example.com`, `SAMPLE`, documentation IP ranges such as `203.0.113.0/24`).
- **All outbound HTTP goes through `app.services.outbound` / `SafeHttpClient`.** Do not add `httpx`/`requests` calls elsewhere.
- **Side effects need explicit approval.** New connector actions that send, pay, write or delete must set `side_effect=True`
  (and `billable=True` where money moves) so test mode simulates them.
- **Do not overstate connector status.** A connector is `beta` when it has real endpoint definitions, auth configuration and
  mocked tests; `supported` requires verification against the live API (documented in `docs/connectors.md`).

## Development setup

```bash
./scripts/setup.sh          # creates .env with random keys, installs backend + frontend deps
./scripts/dev.sh            # backend on :8000, frontend on :3000
./scripts/test.sh           # ruff + pytest + frontend lint/typecheck/tests
```

## Adding a connector

1. Add a `ConnectorSpec` to `backend/app/connectors/catalog.py` with the official base URL, auth types, scopes,
   `test_action`, actions (method, path, parameters, side-effect flags) and a link to the official docs.
2. Add mocked tests in `tests/test_connectors.py` covering the connection test, every action's request shape and auth.
3. Document it in `docs/connectors.md`. Keep `status="beta"` until it has been verified against the real API.

## Pull requests

- Keep changes focused; describe the behaviour change and how you tested it.
- `ruff check backend/app tests --config backend/pyproject.toml`, `pytest`, `npm run lint`, `npm run typecheck`, `npm test` must pass.
- Database changes need an Alembic migration in `backend/alembic/versions/`.
- Security-relevant changes (auth, SSRF, webhooks, secrets, codegen validation) need a test proving the protection.

By contributing you agree that your contributions are licensed under the MIT License.
