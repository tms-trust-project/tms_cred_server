# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Build & Verification Rules
- Always run `cargo check` after making code changes.
- Before finishing any task, run `cargo clippy -- -D warnings`, `cargo test`, and `cargo fmt --check`.
- Prefer idiomatic error handling (`thiserror` for libraries, `anyhow` for binaries) and avoid `.unwrap()` in production code.

# Commands
- Run locally: `cargo run` (must be launched from a directory containing `resources/`; defaults to root dir `~/.tms`, override with `--root-dir` or `TMS_ROOT_DIR`). `--help` lists flags; `--init-db` runs migrations on first start (normally the tms-api server owns the schema).
- Run a single test: `cargo test <test_name>` (e.g. `cargo test print_config`). Unit tests are minimal (only in `src/utils/config.rs`); real verification is the shell smoke test in `test/` (see `test/README.md`).
- Required env: `TMS_DB_USER_PASSWORD` (server panics without it). Optional: `TMS_DB_USER`, `TMS_DB_HOST`, `TMS_DB_PORT`, `TMS_DB_DB_NAME`. Requires a reachable PostgreSQL.
- Swagger UI is served at `/`; OpenAPI spec at `/spec` and `/spec_yaml`; APIs under `/v1`.

# Architecture
Single Rust binary (`tms_server`) built on `poem` + `poem-openapi` (REST/Swagger), `sqlx` (PostgreSQL only), `clap`, `tokio`. It issues/serves SSH keypairs for the Trust Manager System.

- **Startup flow (`src/main.rs`)**: parse args (lazy_static `TMS_CMD_ARGS`) -> refuse root -> init keygen -> create/populate root data dir (`TMS_DIRS`) -> init logging -> lazy `RUNTIME_CTX` (reads `tms.toml`, builds DB URL from env, connects pool, optionally runs migrations) -> seed default admin/test IdP/RP/clients/keys -> serve HTTP or HTTPS (decided by `http_addr` prefix in `tms.toml`).
- **Global state**: `RUNTIME_CTX` (in `main.rs`, type in `utils/config.rs`) holds config, the DB pool, authz specs and dirs; modules access it via `crate::RUNTIME_CTX`. Initialization order matters because the lazy statics depend on each other.
- **Endpoints**: `src/v1/tms/` (`pubkeys_create`, `pubkeys_retrieve`, `pubkeys_delete`, `version`), registered via the `api!` macro in `main.rs`. A new endpoint needs a module in `src/v1/tms.rs` plus registration in `main.rs`. `src_v1_tms/` at repo root holds legacy endpoint files that are **not compiled** (not in `src/`).
- **`src/utils/`**: `config.rs` (args, `tms.toml` parsing, dir setup, authz specs), `authz.rs` (client/admin checks via `X-TMS-*` headers and hashed secrets), `db.rs` + `db_statements.rs` (SQL as constants) + `db_types.rs`, `db_init.rs` (pool + migrations), `keygen.rs` (ssh-key generation), `implicit_mode.rs` (auto-created delegations when `enable_implicit = true`), `tms_utils.rs`, `errors.rs`.
- **Resources**: `resources/` (config `tms.toml`, `log4rs.yml`, certs, `migrations/*.sql`) is copied into the root dir on first run. Migrations only run with `--init-db`.
- **`build.rs`** embeds git branch/commit/dirty/timestamp/rustc into the binary; under Nix these must be supplied as env vars (`GIT_BRANCH`, etc.).
- **Deployment** lives in `deployment/` (docker, kubernetes, native systemd, nix); `deployment/tms_server_openapi.yml` is the API spec. Crate has `#![forbid(unsafe_code)]`.
