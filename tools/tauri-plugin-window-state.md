# tauri-plugin-window-state

- **Type:** library
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/tauri-plugin-window-state/2.5.1
- **GitHub repo:** [https://github.com/tauri-apps/plugins-workspace](https://github.com/tauri-apps/plugins-workspace) @ tauri-plugin-window-state 2.5.1 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-30)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Planned for Purrsist: persist window position; test monitor removal and DPI changes.

## Safe install

Safe install (fixes applied):
Cargo.toml: tauri-plugin-window-state = "=2.5.1" (persist window position; test monitor removal and DPI changes). Commit Cargo.lock.

## YOLO install

YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-window-state = "2"

## Install notes

Add when the Purrsist Cargo workspace is created; restrict Tauri capabilities per window.
