# @tauri-apps/cli (npm)

- **Type:** CLI
- **Category:** developer tools
- **Official URL:** https://www.npmjs.com/package/@tauri-apps/cli
- **GitHub repo:** [https://github.com/tauri-apps/tauri](https://github.com/tauri-apps/tauri) @ npm 2.13.0 (Apache-2.0 OR MIT)
- **Price:** Free (Apache-2.0 OR MIT)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Tauri (official tauri-apps release on [crates.io](http://crates.io); checked by Codex Sol and Claude 2026-12-09): safe. Same CLI as the cargo tauri-cli row, shipped through npm; Purrsist uses the cargo CLI instead.

## Safe install

Safe install (fixes applied):
npm install --save-dev --save-exact @tauri-apps/cli@2.13.0 (commit the lockfile; use npm ci)

## YOLO install

YOLO (your own risk): skips the exact pin.
npm install --save-dev @tauri-apps/cli

## Install notes

Skip for Purrsist: one CLI only (the cargo one).
