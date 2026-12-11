# cargo-deny

- **Type:** CLI
- **Category:** developer tools, security
- **Official URL:** https://crates.io/crates/cargo-deny/0.22.3
- **GitHub repo:** [https://github.com/EmbarkStudios/cargo-deny](https://github.com/EmbarkStudios/cargo-deny) @ 0.22.3 = ad2e4bf (MIT OR Apache-2.0; [crates.io](http://crates.io) release 2026-12-03; .crate sha256 39c10a2c…cfd506)
- **Price:** Free (MIT OR Apache-2.0)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude (code read @ad2e4bfa0993badcdc05f40041a967f181494886 / cargo-deny 0.22.3, 2026-12-09): safe. The published crate matches the 0.22.3 tag. It has no build script and no proc-macro of its own, and the binary links no HTTP client, because the only HTTP crates in Cargo.lock are dev-dependencies. All network access goes through the git and cargo command-line tools: a shallow clone of the public RustSec advisory database into the cargo home, cargo fetch and cargo metadata for your own dependencies, and a std-replacement-data clone into %TEMP% only when you opt in. --offline switches all of these off. The same-maintainer crates tame-index, krates and spdx add no network code. No code reads tokens or credentials, sends telemetry, or updates itself. The fixes are hardening for CI: pass --locked and --config deny.toml, and keep std-replacements unset.

## Safe install

Safe install (fixes applied):
cargo install cargo-deny --version 0.22.3 --locked
# In the project root (deny.toml committed there, no [bans] std-replacements):
cargo deny --locked --config deny.toml check
# Fully offline run (refresh the DB at least every 90 days with cargo deny fetch db):
cargo deny --frozen --config deny.toml check

## YOLO install

YOLO (your own risk): skips pinning Cargo.lock during the check, skips pinning the config file, and allows a bare cargo deny fetch that also downloads std-replacement-data into %TEMP%.
cargo install cargo-deny --version 0.22.3 --locked
cargo deny check

## Install notes

Safe: code-reviewed; ask the user before installing.
Needs Rust 1.95+, the MSVC C build tools (ring, zstd-sys) and git on PATH. Global flags (--locked, --offline, --config) go before the subcommand: cargo deny --locked check.
