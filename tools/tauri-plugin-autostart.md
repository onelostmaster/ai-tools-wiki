# tauri-plugin-autostart

- **Type:** library
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/tauri-plugin-autostart/2.7.0
- **GitHub repo:** [https://github.com/tauri-apps/plugins-workspace](https://github.com/tauri-apps/plugins-workspace) @ tauri-plugin-autostart 2.7.0 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-10-01)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Later
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Planned for Purrsist: optional launch at login; verify packaged behavior.

## Safe install

Safe install (fixes applied):
Cargo.toml: tauri-plugin-autostart = "=2.7.0" (optional launch at login; verify packaged behavior). Commit Cargo.lock.

## YOLO install

YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-autostart = "2"

## Install notes

Add when the Purrsist Cargo workspace is created; restrict Tauri capabilities per window.
