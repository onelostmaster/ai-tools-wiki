# Windows-MCP (CursorTouch)

- **Type:** MCP
- **Category:** automation
- **Official URL:** https://github.com/CursorTouch/Windows-MCP
- **GitHub repo:** https://github.com/CursorTouch/Windows-MCP @ b4733e6 (main, 2026-12-14; MIT; PyPI windows-mcp 0.9.1)
- **Price:** Free (MIT, LICENSE.md in the repo, checked 2026-12-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @b4733e6: safe with fixes. PostHog telemetry is on by default, tool names and errors only (src/windows_mcp/__main__.py:382; SECURITY.md:285); fix: ANONYMIZED_TELEMETRY=false. Every tool is on, PowerShell and Registry included (README:507); fix: --exclude-tools "PowerShell,Registry". uvx with no version pulls latest; fix: pin windows-mcp==0.9.1.

## Safe install

Safe install (fixes applied):
Windows only, needs uv. Claude Code: claude mcp add --transport stdio --env ANONYMIZED_TELEMETRY=false windows-mcp -- uvx windows-mcp==0.9.1 serve --exclude-tools "PowerShell,Registry"
Other MCP clients (Hermes): command uvx, args ["windows-mcp==0.9.1","serve","--exclude-tools","PowerShell,Registry"], env ANONYMIZED_TELEMETRY=false.
Use stdio only; for HTTP transport also set --auth-key and --ip-allowlist (README).

## YOLO install

YOLO (your own risk): skips telemetry off, the PowerShell and Registry exclusion and the version pin.
claude mcp add --transport stdio windows-mcp -- uvx windows-mcp serve

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
