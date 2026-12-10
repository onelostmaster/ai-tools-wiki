# tauri-cli

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://v2.tauri.app/reference/cli/
- **GitHub repo:** [https://github.com/tauri-apps/tauri](https://github.com/tauri-apps/tauri) @ tauri-cli 2.13.0 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-28)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. The cargo tauri command: dev, build, bundle and updater signing (cargo tauri signer).

## Safe install

Safe install (fixes applied):
cargo install tauri-cli --version 2.13.0 --locked

## YOLO install

YOLO (your own risk): skips the version pin and --locked.
cargo install tauri-cli

## Install notes

Installed on the M18 laptop for Purrsist (pinned, --locked).
