# cargo-machete

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-machete/0.10.1
- **GitHub repo:** https://github.com/bnjbvr/cargo-machete @ 431e757 (tag v0.10.1; MIT; crates.io 0.10.1)
- **Price:** Free (MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-10

## Safety reason

Claude code read v0.10.1 @431e757 (2026-12-10): no build.rs, no network crates (Cargo.toml dependencies); the default run only greps sources. Opt-in flags change files: --fix rewrites Cargo.toml (src/main.rs:215-218) and --with-metadata runs cargo metadata, which can update Cargo.lock (metadata_cache.rs:126-130; printers/stdout.rs:100). Fix: pin the version with --locked, and run --fix only on a clean git tree.

## Safe install

Safe install (fixes applied): Windows with rustup: cargo install cargo-machete --version 0.10.1 --locked. Run cargo machete read-only first; use --fix or --with-metadata only on a clean git tree so you can review the diff. Android: no.

## YOLO install

YOLO (your own risk): skips the version pin and lockfile: cargo install cargo-machete, then cargo machete --fix straight away.

## Install notes

Reviewed v0.10.1 @431e757 (Claude, 2026-12-10): use the Safe install. Finds unused dependencies in Rust Cargo.toml files.
