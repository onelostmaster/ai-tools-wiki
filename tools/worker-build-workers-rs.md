# worker-build (workers-rs)

- **Type:** CLI
- **Category:** developer tools, building a site
- **Official URL:** https://developers.cloudflare.com/workers/languages/rust/
- **GitHub repo:** [https://github.com/cloudflare/workers-rs](https://github.com/cloudflare/workers-rs) @ worker-build 0.9.0 (Apache-2.0; [crates.io](http://crates.io) release 2026-11-11)
- **Price:** Free (Apache-2.0)
- **Decision:** Later
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Cloudflare (official workers-rs release; checked by Codex Sol and Claude 2026-12-09): safe. Builds Rust Workers to Wasm; Purrsist picked a TypeScript Worker, so this waits.

## Safe install

Safe install (fixes applied):
cargo install worker-build --version 0.9.0 --locked

## YOLO install

YOLO (your own risk): skips the version pin and --locked.
cargo install worker-build

## Install notes

Only if a Rust Worker is chosen; pair with the worker 0.9.0 crate.
