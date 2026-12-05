# Webapp testing

How to test `hallucinator-webapp`. Paths are relative to [`hallucinator-rs/crates/hallucinator-webapp/`](../../hallucinator-rs/crates/hallucinator-webapp/).

## Tests

- Run `cargo test` in the crate. It is its own Cargo workspace, so a test run in `hallucinator-rs/` does not include it.
- `cargo test` also runs `node tests/e2e-web.test.mjs` (test `web_client_passes_vectors`): the browser client against the shared E2E vectors. Without `node` it is skipped.
- `tests/e2e_vectors.json` is a copy of Catelier's `server/tests/e2e_vectors.json`. Copy it again when that file changes. The test `vectors_match_catelier` compares the two (`CATELIER_DIR` sets where Catelier is). It is skipped when the file is not there.

## Slow runs

A run with not-found references can take about 7 minutes. Without `s2_api_key` in the hallucinator config, Semantic Scholar answers 429 and is retried.

## UI checks on a copy of the data

Do not check the UI against a live data dir. Use a copy:

1. Copy the DB: `sqlite3 <live data dir>/webapp.db ".backup <dir>/webapp.db"`. The default data dir is in the README's [Options](../../hallucinator-rs/crates/hallucinator-webapp/README.md#options).
2. Make an account in the copy: `hallucinator-webapp --data-dir <dir> create-user …`.
3. Run `target/release/hallucinator-webapp --data-dir <dir> --static-dir static` with `HALLUCINATOR_WEB_BIND=127.0.0.1:<port>`.
   - `--static-dir` serves the edited files without a rebuild.
   - Unset `HALLUCINATOR_E2E_KEY_FILE` for plain mode.
   - For the key screen, make a throwaway key with `e2e-key new <dir>/test.key` and set `HALLUCINATOR_E2E_KEY_FILE` to it.

There is no delete-user command. Do not make test accounts in a live data dir.

## Browser checks

Drive a headless Chrome over the DevTools protocol (Node has `WebSocket`). The repo has no Playwright package.
