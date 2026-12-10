# cargo-audit (RustSec)

- **Type:** CLI
- **Category:** developer tools, security
- **Official URL:** https://rustsec.org/
- **GitHub repo:** [https://github.com/rustsec/rustsec](https://github.com/rustsec/rustsec) @ cargo-audit 0.23.0 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-10)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

RustSec (official Rust security advisory project; [crates.io](http://crates.io) release checked by Codex Sol and Claude 2026-12-09): safe. Checks Cargo.lock against the RustSec advisory database (fetches the database over HTTPS).

## Safe install

Safe install (fixes applied):
cargo install cargo-audit --version 0.23.0 --locked

## YOLO install

YOLO (your own risk): skips the version pin and --locked.
cargo install cargo-audit

## Install notes

Installed on the M18 laptop for Purrsist (pinned, --locked). Run: cargo audit
