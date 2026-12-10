# cargo-machete

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-machete/0.10.1
- **GitHub repo:** [https://github.com/bnjbvr/cargo-machete](https://github.com/bnjbvr/cargo-machete) @ cargo-machete 0.10.1 (MIT; [crates.io](http://crates.io) release 2026-11-16)
- **Price:** Free (MIT)
- **Decision:** Later
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Claude (2026-12-09): unreviewed. Community maintainer's own [crates.io](http://crates.io) release; Codex Sol checked the registry and upstream repo but nobody read the code, so it is not safe yet. Optional later.

## Safe install

Unreviewed: contain it: in Windows Sandbox or a throwaway dev container with no keys or tokens in the environment, run cargo install cargo-machete --version 0.10.1 --locked and use it on a copy of the Purrsist repo; network only for the [crates.io](http://crates.io) download. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Candidate command after review: cargo install cargo-machete --version 0.10.1 --locked
