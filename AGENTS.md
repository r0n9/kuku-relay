# Repository Guidelines

## Project Structure & Module Organization

- `src/main.rs` contains CLI parsing, startup, listener binding, and process orchestration.
- `src/lib.rs` contains relay state, authentication, peer discovery, WebSocket/UDP forwarding, and shared protocol logic.
- `src/http_relay.rs` implements the HTTP tunnel transport used by the relay.
- Tests live beside the implementation in `src/main.rs` and `src/lib.rs`; there is no separate `tests/` tree.
- `scripts/` holds the installer, Docker launcher, and manual upgrade helper. `assets/` contains README diagrams and demos. `.github/workflows/ci-release.yml` defines CI and release packaging.

## Build, Test, and Development Commands

Run these from the repository root:

```bash
cargo fmt --all -- --check       # verify rustfmt output
cargo clippy --all-targets -- -D warnings
cargo test --locked              # run unit and async tests
cargo build --release --locked   # build the optimized relay binary
cargo run -- --port 17690        # run locally on TCP/UDP port 17690
bash -n scripts/*.sh             # syntax-check deployment scripts
```

`Cargo.lock` is committed; preserve it with `--locked` for reproducible builds. The CI workflow runs the script check, Clippy, and tests.

## Coding Style & Naming Conventions

Use Rust 2024 idioms, four-space indentation, and `rustfmt`; keep `#![forbid(unsafe_code)]` intact. Name functions, modules, and locals in `snake_case`, types and traits in `UpperCamelCase`, and constants in `SCREAMING_SNAKE_CASE`. Prefer small, explicit helpers and preserve bounded input handling and constant-time authentication checks when changing protocol code.

## Testing Guidelines

Add focused `#[test]` or `#[tokio::test]` cases next to the code they exercise. Name tests for observable behavior (for example, `rejects_invalid_access_key`). Run `cargo test --locked` and the Clippy command before submitting changes; add script syntax checks when editing `scripts/`.

## Commit & Pull Request Guidelines

Recent commits use short Conventional Commit-style prefixes such as `feat:`, `fix:`, `docs:`, `test:`, and `release:`. Keep subjects concise and imperative, with the affected area in parentheses when useful (for example, `fix(http-relay): ...`).

PRs should explain the behavior change, affected CLI/environment settings, and security or compatibility impact. Include validation commands and results, update `README.md` or assets for user-facing changes, and attach screenshots or diagrams when documentation visuals change. Never commit access keys, enrollment tokens, or generated credentials.
