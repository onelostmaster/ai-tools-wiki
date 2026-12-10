# cargo-udeps

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-udeps/0.1.61
- **GitHub repo:** [https://github.com/est31/cargo-udeps](https://github.com/est31/cargo-udeps) @ cargo-udeps 0.1.61 (MIT OR Apache-2.0; [crates.io](http://crates.io) release 2026-04-29)
- **Price:** Free (MIT OR Apache-2.0)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Claude (2026-12-09): unreviewed. Community maintainer's own [crates.io](http://crates.io) release; Codex Sol checked the registry and upstream repo but nobody read the code, so it is not safe yet. Skip: Purrsist stays on stable.

## Safe install

Unreviewed: contain it: in Windows Sandbox or a throwaway dev container with no keys or tokens in the environment, run cargo install cargo-udeps --version 0.1.61 --locked; it needs a nightly toolchain, so install nightly inside the sandbox only, never in the Purrsist rust-toolchain.toml pin. Use it on a copy of the repo. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Candidate command after review: cargo install cargo-udeps --version 0.1.61 --locked
