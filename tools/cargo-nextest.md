# cargo-nextest

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/cargo-nextest/0.9.152
- **GitHub repo:** [https://github.com/nextest-rs/nextest](https://github.com/nextest-rs/nextest) @ cargo-nextest-0.9.152 = 26ebeda (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-13; .crate sha256 19ce45bd…3503f)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude (code read @26ebeda79b9ae1d008cf64ddb01984bcaa6e1239 / cargo-nextest 0.9.152, 2026-12-09): safe. The crate's files match the GitHub release tag byte for byte; its .cargo_vcs_info.json sha differs only because upstream's publish script makes a throwaway local commit (scripts/[cargo-release-publish.sh:39](http://cargo-release-publish.sh:39)-50). All same-maintainer dependencies match their Cargo.lock checksums. A normal cargo nextest run starts only cargo, rustc, the test binaries and the scripts or runners the project configures. It sends no telemetry, reads no credentials, and writes nothing outside the target dir unless the experimental recording feature is turned on. The one network path is the manual cargo nextest self update command (default feature): it downloads from [get.nexte.st](http://get.nexte.st), trusts the checksum from that same host or only warns when it is missing (nextest-runner [update.rs:594](http://update.rs:594)-610), and replaces the binary. Building with --no-default-features --features default-no-update leaves it out, and also skips the aws-lc-sys and ring C builds.

## Safe install

Safe install (fixes applied):
cargo install cargo-nextest --version 0.9.152 --locked --no-default-features --features default-no-update
cargo nextest run --locked --workspace

## YOLO install

YOLO (your own risk): skips removing the built-in self-updater (and its TLS / aws-lc native build).
cargo install cargo-nextest --version 0.9.152 --locked
cargo nextest run --locked --workspace

## Install notes

Safe: code-reviewed; ask the user before installing.
With the fix, cargo nextest self update refuses to run: upgrade by re-running cargo install with the new version after a new review. cargo install still downloads crates and builds zstd-sys with the MSVC C compiler (normal).
