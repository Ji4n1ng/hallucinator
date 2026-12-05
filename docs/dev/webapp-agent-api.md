# Webapp agent API

How the agent API of `hallucinator-webapp` is built, and what to keep in step when you change it. Paths are relative to [`hallucinator-rs/crates/hallucinator-webapp/`](../../hallucinator-rs/crates/hallucinator-webapp/).

Setup and use are in the crate's [README](../../hallucinator-rs/crates/hallucinator-webapp/README.md): the `--e2e-key-file` flags, `e2e-key new`, key rotation, the `agent add|list|issue|rotate|revoke` commands and the service installer. Do not repeat them here.

## End-to-end encryption

- With a key file, every API call goes sealed through `POST /api/e2e` (E2E protocol v1, `src/e2e.rs`, `static/e2e.js`). A plain call gets HTTP 400 `{"e2e":"required"}`.
- Only `GET /api/health` (it lists the key ids) and the page shells stay plain. `/api/docs`, `/api/docs/reference` and `/llms.txt` need the tunnel too, but no account.
- On plain http the browser has no WebCrypto. The vendored `static/noble.js` then does the crypto.
- An event stream cannot be sealed: SSE through the tunnel answers 406. The browser polls for live progress instead.

## Agent accounts

- An agent account has kind `agent`, role `user`, no password, and is never an admin.
- `agent issue` and `agent rotate` write the token only to standard output, which must be a pipe. `agent revoke` works at once, with no restart.

## Agent guide

- The guide is [`API-GUIDE.md`](../../hallucinator-rs/crates/hallucinator-webapp/API-GUIDE.md): a quick start, then every endpoint. It is served at `GET /api/agent/guide` (`?section=<slug>`). `GET /api/agent/whoami` names the caller.
- The test `guide_and_routes_match` (`src/api/tests.rs`) fails when a route and the guide differ. Change both in the same commit.
- `## Quick start` is one `##` section of at most 150 lines, with `###` parts (since HALLU-004).
- `?section=` takes a `##` slug or a `###` slug, for example `quick-start`, `check-a-paper`, `get-api-runs-id-report`.
- Tests in `src/api/agent.rs` check the quick start's length and parts, and that slugs are unique.
- Do not add a new `##` section before `## Endpoint reference`.

## Audit log

- Every agent call and every change goes to the audit log. It is kept 90 days, without query strings or bodies.
- Read it on the Admin page → Audit log, or with `GET /api/admin/audit?account=&kind=agent|person`.
