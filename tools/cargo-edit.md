# cargo-edit

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-edit/0.13.14
- **GitHub repo:** [https://github.com/killercup/cargo-edit](https://github.com/killercup/cargo-edit) @ cargo-edit 0.13.14 (MIT OR Apache-2.0; [crates.io](http://crates.io) release 2026-10-21)
- **Price:** Free (MIT OR Apache-2.0)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Claude (2026-12-09): unreviewed. Community maintainer's own [crates.io](http://crates.io) release; Codex Sol checked the registry and upstream repo but nobody read the code, so it is not safe yet. Skip: cargo add and cargo remove are built in.

## Safe install

Unreviewed: contain it: not needed (cargo add and cargo remove are built into Cargo). If wanted anyway: in Windows Sandbox or a throwaway dev container with no keys or tokens, run cargo install cargo-edit --version 0.13.14 --locked and use it on a copy of the repo. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Candidate command after review: cargo install cargo-edit --version 0.13.14 --locked
