# Magnitude local inference engine (magnitudedev)

- **Type:** app
- **Category:** AI, developer tools
- **Official URL:** https://magnitude.dev
- **GitHub repo:** https://github.com/magnitudedev/magnitude @ b073d20 (Apache-2.0)
- **Price:** Free, Apache-2.0 (LICENSE and README.md:89, checked 2026-12-02); models run locally
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

the wiki code read @b073d20 (2026-12-02, checking a review bot's light read): safe with fixes. It serves on 127.0.0.1:10100 by default, OpenAI-compatible /inference/v1 and Anthropic-compatible /inference/anthropic, with no API key needed locally (cli/src/agent-docs/topics/headless.md:44-49). Engine telemetry is OpenTelemetry spans to a local collector only and a no-op without one (inference/engine/src/telemetry.rs:1-9); no product analytics library found. Auto-update is on by default: it downloads releases in the background and restarts itself (headless.md:224-231; packages/daemon-management/src/desktop-native/update-preferences.ts:24 defaults autoDownloadUpdates to true); updates are checked against a publisher key (packages/daemon-management/src/application-update/update-configuration.ts:6-12). README.md:37-38 offers curl | sh and irm | iex installers.

## Safe install

Safe install (fixes applied):
Windows: install with the Windows x64 installer from magnitude.dev/download (README), not irm | iex. Before first use set "autoDownloadUpdates": false in %USERPROFILE%\.magnitude\\config.json so updates install only when you run magnitude update install (headless.md:231). Keep the default 127.0.0.1 address and never open port 10100 to your network. Claude Code and Hermes: point them at http://127.0.0.1:10100/inference/anthropic or /inference/v1 (headless.md:47-48). Android, claude.ai: no.

## YOLO install

YOLO (your own risk): skips the installer route, auto-update off and localhost-only.
irm https://magnitude.dev/install.ps1 | iex (README.md:38), leave updates on, expose the server to other devices.

## Install notes

Safe, but ask the user before installing.
Windows desktop app or CLI with a GPU; connects to Claude Code and Hermes through local endpoints.
