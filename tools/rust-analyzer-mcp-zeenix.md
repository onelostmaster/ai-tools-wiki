# rust-analyzer-mcp (zeenix)

- **Type:** MCP
- **Category:** developer tools
- **Official URL:** https://github.com/zeenix/rust-analyzer-mcp
- **GitHub repo:** [https://github.com/zeenix/rust-analyzer-mcp](https://github.com/zeenix/rust-analyzer-mcp) @ 6b0e839 (MIT; pushed 2026-10-30)
- **Price:** Free (MIT)
- **Decision:** Later
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

No fix: rust-analyzer runs the build scripts and proc-macros of the code it opens, so point it only at your own repo. Codex Sol (pinned client read 2026-12-09): caution. Starts rust-analyzer as a subprocess. Network calls, install hooks and telemetry are unverified: no keys in its environment.

## Safe install

Safe install (fixes applied):
cargo install rust-analyzer-mcp --version 0.4.0 --locked (pinned; [crates.io](http://crates.io) 0.4.0, 2026-08-22; README "Installation")
Claude Code (Windows): add it per project only, in .mcp.json at the Purrsist repo root: \{"mcpServers": \{"rust-analyzer": \{"command": "rust-analyzer-mcp"\}\}\} (README "Configuration", Option 1), never user-wide, so it only opens your own code. No keys in its environment.

## YOLO install

YOLO (your own risk): skips the version pin, --locked and the per-project scope.
cargo install rust-analyzer-mcp, then add it user-wide in ~/.claude.json (README "Configuration", Option 2).

## Install notes

Caution: read the Safety reason and ask the user before installing.
Later: revisit when agents need code navigation; the installed rust-analyzer covers editor work.
