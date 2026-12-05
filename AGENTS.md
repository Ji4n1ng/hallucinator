# Hallucinator

Detects fabricated references in academic papers: it checks each citation against CrossRef, arXiv, DBLP, Semantic Scholar and other databases. What it does and how to install it: [README.md](README.md).

This repo is a fork of [gianlucasb/hallucinator](https://github.com/gianlucasb/hallucinator). Fork additions stay apart from upstream code, so `git merge upstream/main` stays free of conflicts. List each fork change in [FORK.md](FORK.md). Upstream's own guidance is in [CLAUDE.md](CLAUDE.md).

## Layout

- `hallucinator-rs/`: the Rust workspace (all new work goes here). Crates in `crates/`: `hallucinator-parsing` (reference extraction), `hallucinator-core` (validation), database backends (`-dblp`, `-acl`, `-openalex`, `-local-corpus`, …), `hallucinator-cli`, `hallucinator-tui`, `hallucinator-reporting`. Python tests: `hallucinator-rs/tests/`.
- `hallucinator-rs/crates/hallucinator-webapp/`: the fork's multi-user web app, in its own Cargo workspace ([README](hallucinator-rs/crates/hallucinator-webapp/README.md), [API.md](hallucinator-rs/crates/hallucinator-webapp/API.md), [API-GUIDE.md](hallucinator-rs/crates/hallucinator-webapp/API-GUIDE.md)).
- `legacy/`: the frozen Python version. Critical fixes only.
- `docs/`: upstream's mdBook. `docs/dev/`: developer notes (below).
- `DESIGN.md`: the webapp's design tokens.

## Build and test

- Core: `cd hallucinator-rs && cargo build --release -p hallucinator-cli`, then `cargo test`. CI also runs `cargo fmt --all --check` and `cargo clippy --workspace --all-targets -- -D warnings` there.
- Webapp: `cd hallucinator-rs/crates/hallucinator-webapp && cargo test && cargo build --release`. Details: [docs/dev/webapp-testing.md](docs/dev/webapp-testing.md).

## Docs

Facts about this code (layout, build, tests, pitfalls) go in `docs/dev/`, in the same commit as the code. Update the matching file first. Add a new file to this list.

- `webapp-agent-api.md`: E2E, agent accounts, the agent guide and its tests, audit log
- `webapp-frontend.md`: UI rules, `static/app.js` helpers, fonts, `ASSETS`
- `webapp-testing.md`: webapp tests, UI checks on a copy of the data
