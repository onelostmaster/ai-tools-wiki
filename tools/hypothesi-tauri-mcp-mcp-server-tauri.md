# Hypothesi Tauri MCP (mcp-server-tauri)

- **Type:** MCP
- **Category:** developer tools
- **Official URL:** https://github.com/hypothesi/mcp-server-tauri
- **GitHub repo:** [https://github.com/hypothesi/mcp-server-tauri](https://github.com/hypothesi/mcp-server-tauri) @ 44a67e3 (MIT; pushed 2026-12-09)
- **Price:** Free (MIT)
- **Decision:** Later
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

No fix: it exists to run JavaScript in the webview and IPC commands for an agent, so it stays caution and stays out of release builds. Codex Sol (pinned files read 2026-12-09): caution. The CLI skill can run JavaScript in the webview and execute IPC commands; the bridge opens a TCP WebSocket listener; the root package has a Husky prepare hook. Claude (bridge README @44a67e3, 2026-12-09): the bridge binds 0.0.0.0 (all network interfaces) by default; Safe install binds it to 127.0.0.1. Telemetry across the package is unverified: debug sessions on test data only.

## Safe install

Safe install (fixes applied):
([localhost](http://localhost) only; bridge README "Custom Configuration").
Claude Code (Windows): claude mcp add tauri -- npx -y @hypothesi/tauri-mcp-server@0.13.3 (version pinned; skips the aix installer, which configures every AI assistant it detects).
Test data only: no customer photos or keys in the debug app.

## YOLO install

YOLO (your own risk): skips the version pins, the debug-only guard and the [localhost](http://localhost) bind.
npx -y @a1st/aix add mcp tauri --command 'npx @hypothesi/tauri-mcp-server' --user, then cargo add tauri-plugin-mcp-bridge and .plugin(tauri_plugin_mcp_bridge::init())

## Install notes

Caution: read the Safety reason and ask the user before installing.
Later: local debug of test builds only, kept out of release builds.
