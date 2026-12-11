# rustup (Rust toolchain and cross-compile targets)

- **Type:** CLI
- **Category:** developer tools, coding
- **Official URL:** https://rustup.rs
- **Price:** Free
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-10

## Safety reason

The Rust project's own installer and distribution server.

## Safe install

Not written yet: use Install notes and the fixes in the Safety reason.

## YOLO install

Not written yet.

## Install notes

Purrsist pins Rust 1.100.1 in rust-toolchain.toml; rustup downloads that toolchain and its listed targets from [static.rust-lang.org](http://static.rust-lang.org) on the first cargo run. Targets added 2026-12-10: aarch64-linux-android, armv7-linux-androideabi, i686-linux-android, x86_64-linux-android, aarch64-apple-darwin, x86_64-apple-darwin, aarch64-apple-ios, aarch64-apple-ios-sim, x86_64-apple-ios. On GitHub macOS runners set RUSTUP_TOOLCHAIN=stable and add only the one target a job needs.
