# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This repository is the early-stage **zero2prod** Rust project from [*Zero To Production In Rust*](https://www.zero2prod.com/). At the current commit it is a single Cargo crate with no runtime dependencies and a `Hello, world!` binary. No HTTP server, database, or external services are wired up yet.

### Services

| Service | Required | How to run |
|---------|----------|------------|
| `zero2prod` binary | Yes | `cargo run` from the repo root |

PostgreSQL, Redis, email providers, and background workers are part of the book's later chapters but are **not** present in this codebase yet.

### Standard commands

All quality checks use Cargo (see `Cargo.toml`):

- **Run:** `cargo run`
- **Build:** `cargo build` (debug) or `cargo build --release`
- **Test:** `cargo test`
- **Lint:** `cargo clippy -- -D warnings`
- **Format check:** `cargo fmt --check`
- **Format:** `cargo fmt`

### Gotchas

- There is no README, Makefile, Docker setup, or `.env` file in this repo yet.
- `[dependencies]` in `Cargo.toml` is empty, so `cargo build` on startup is fast and sufficient to refresh the environment.
- `cargo clippy` is not run automatically by `cargo build`; run it explicitly when validating changes.
