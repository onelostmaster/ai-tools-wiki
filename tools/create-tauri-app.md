# create-tauri-app

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://v2.tauri.app/start/create-project/
- **GitHub repo:** [https://github.com/tauri-apps/create-tauri-app](https://github.com/tauri-apps/create-tauri-app) @ create-tauri-app 4.8.1 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-12-03)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Official scaffolder for new Tauri 2 projects; run once when the Purrsist workspace is created.

## Safe install

Safe install (fixes applied):
cargo install create-tauri-app --version 4.8.1 --locked

## YOLO install

YOLO (your own risk): skips the version pin and --locked.
cargo install create-tauri-app

## Install notes

Run once from the intended parent folder, then build with cargo tauri.
