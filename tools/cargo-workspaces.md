# cargo-workspaces

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-workspaces/0.4.2
- **GitHub repo:** [https://github.com/pksunkara/cargo-workspaces](https://github.com/pksunkara/cargo-workspaces) @ cargo-workspaces 0.4.2 (MIT; [crates.io](http://crates.io) release 2025-12-03)
- **Price:** Free (MIT)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Claude (2026-12-09): unreviewed. Community maintainer's own [crates.io](http://crates.io) release; Codex Sol checked the registry and upstream repo but nobody read the code, so it is not safe yet. Skip: plain Cargo workspaces are enough.

## Safe install

Unreviewed: contain it: not needed (plain Cargo workspaces are enough). If wanted anyway: in Windows Sandbox or a throwaway dev container with no keys or tokens (no [crates.io](http://crates.io) publish token), run cargo install cargo-workspaces --version 0.4.2 --locked and use it on a copy of the repo. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Candidate command after review: cargo install cargo-workspaces --version 0.4.2 --locked
