# tauri

- **Type:** library
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/tauri/2.13.0
- **GitHub repo:** [https://github.com/tauri-apps/tauri](https://github.com/tauri-apps/tauri) @ tauri 2.13.0 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-28)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Planned for Purrsist: enable the tray-icon feature.

## Safe install

Safe install (fixes applied):
Cargo.toml: tauri = "=2.13.0" (enable the tray-icon feature). Commit Cargo.lock.

## YOLO install

YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri = "2"

## Install notes

Add when the Purrsist Cargo workspace is created; restrict Tauri capabilities per window.
