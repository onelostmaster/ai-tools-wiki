# cargo-llvm-cov

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-llvm-cov/0.9.4
- **GitHub repo:** https://github.com/taiki-e/cargo-llvm-cov @ 72dbaf9 (tag v0.9.4; Apache-2.0 OR MIT; crates.io 0.9.4)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-11

## Safety reason

Claude code read v0.9.4 @72dbaf9 (2026-12-11): no build.rs and no network crates (Cargo.toml dependencies); it runs cargo, rustc and llvm-cov locally. When llvm-tools-preview is missing it offers to run rustup component add, asking first unless CARGO_LLVM_COV_SETUP=yes (src/context.rs:153-180); --open launches your browser (report.rs:193). Fix: add the component yourself and set CARGO_LLVM_COV_SETUP=no.

## Safe install

Safe install (fixes applied): Windows with rustup: rustup component add llvm-tools-preview, then cargo install cargo-llvm-cov --version 0.9.4 --locked; set CARGO_LLVM_COV_SETUP=no in your user environment so it never installs components on its own. Android: no.

## YOLO install

YOLO (your own risk): skips the version pin: cargo install cargo-llvm-cov and let it set up llvm-tools-preview with CARGO_LLVM_COV_SETUP=yes.

## Install notes

Reviewed v0.9.4 @72dbaf9 (Claude, 2026-12-11): use the Safe install. Code coverage reports for Rust tests (HTML, lcov, Cobertura).
