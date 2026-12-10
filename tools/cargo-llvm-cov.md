# cargo-llvm-cov

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-llvm-cov/0.9.4
- **GitHub repo:** [https://github.com/taiki-e/cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) @ cargo-llvm-cov 0.9.4 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-12-06)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Later
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Claude (2026-12-09): unreviewed. Community maintainer's own [crates.io](http://crates.io) release; Codex Sol checked the registry and upstream repo but nobody read the code, so it is not safe yet. Optional later.

## Safe install

Unreviewed: contain it: in Windows Sandbox or a throwaway dev container with no keys or tokens in the environment, run cargo install cargo-llvm-cov --version 0.9.4 --locked (plus rustup component add llvm-tools-preview inside the sandbox) and use it on a copy of the Purrsist repo; network only for the downloads. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Candidate command after review: cargo install cargo-llvm-cov --version 0.9.4 --locked
