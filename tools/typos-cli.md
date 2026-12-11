# typos-cli

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/typos-cli/1.53.0
- **GitHub repo:** [https://github.com/crate-ci/typos](https://github.com/crate-ci/typos) @ v1.53.0 = 530a344 (MIT OR Apache-2.0; [crates.io](http://crates.io) release 2026-12-01; .crate sha256 125695b8…290f67)
- **Price:** Free (MIT OR Apache-2.0)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude (code read @530a344fe896d73d3051f14d9985d10463c95fba / typos-cli 1.53.0, 2026-12-09): safe. The published crate matches the v1.53.0 tag. It has no build script, and none of its typos-family dependencies has one either. It makes no network connections, sends no telemetry, starts no processes and reads no credentials. The default typos run only reads files and returns exit code 2 when it finds typos. Files change only with -w/--write-changes, which rewrites and renames files, so CI must never pass it. The remaining effects are small and have fixes: a crash writes a report file to %TEMP% (CI=1 sends it to stderr), parent-folder configs can change the results (--isolated), and the global gitignore is looked up through .gitconfig (--no-ignore-global).

## Safe install

Safe install (fixes applied):
cargo install typos-cli --version 1.53.0 --locked
# CI step (PowerShell), from the project root:
$env:CI = "1"
typos --isolated --no-ignore-global
# With a committed _typos.toml: typos --isolated --no-ignore-global --config _typos.toml

## YOLO install

YOLO (your own risk): skips forcing crash reports to stderr instead of %TEMP%, ignoring parent-folder typos configs, and skipping the global gitignore lookup in .gitconfig.
cargo install typos-cli --version 1.53.0 --locked
typos

## Install notes

Safe: code-reviewed; ask the user before installing.
Needs Rust 1.95 or newer. Exit codes: 0 = clean, 2 = typos found, other = error. Never pass -w in CI.
