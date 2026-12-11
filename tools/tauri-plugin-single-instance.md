# tauri-plugin-single-instance

- **Type:** library
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/tauri-plugin-single-instance/2.5.5
- **GitHub repo:** [https://github.com/tauri-apps/plugins-workspace](https://github.com/tauri-apps/plugins-workspace) @ tauri-plugin-single-instance 2.5.5 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-10-28)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe.; route a second launch to the running app.

## Safe install

Safe install (fixes applied):
Cargo.toml: tauri-plugin-single-instance = "=2.5.5". Commit Cargo.lock.

## YOLO install

YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-single-instance = "2"

## Install notes

Add when the Purrsist Cargo workspace is created; restrict Tauri capabilities per window.
