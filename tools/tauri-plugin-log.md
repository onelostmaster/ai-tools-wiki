# tauri-plugin-log

- **Type:** library
- **Category:** developer tools
- **Official URL:** https://crates.io/crates/tauri-plugin-log/2.10.2
- **GitHub repo:** [https://github.com/tauri-apps/plugins-workspace](https://github.com/tauri-apps/plugins-workspace) @ tauri-plugin-log 2.10.2 (Apache-2.0 OR MIT; [crates.io](http://crates.io) release 2026-11-10)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Planned for Purrsist: local diagnostics; never log license keys or tokens.

## Safe install

Safe install (fixes applied):
Cargo.toml: tauri-plugin-log = "=2.10.2" (local diagnostics; never log license keys or tokens). Commit Cargo.lock.

## YOLO install

YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-log = "2"

## Install notes

Add when the Purrsist Cargo workspace is created; restrict Tauri capabilities per window.
