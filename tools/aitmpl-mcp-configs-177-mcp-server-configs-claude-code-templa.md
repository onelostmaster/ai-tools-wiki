# aitmpl MCP configs (177 MCP server configs, Claude Code Templates)

- **Type:** MCP
- **Category:** developer tools, automation
- **Official URL:** https://www.aitmpl.com/mcps
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02, all 177 files): safe with fixes. 174 pin a version; 3 do not (devtools/markitdown.json uses :latest, android-mcp, mcp-server-nia); fix: pin. 3 put the API token in the URL (web-data/brightdata.json, devtools/logfire.json, devtools/microsoft-clarity.json); fix: pass it as an env var or header. Each server needs its own review before use.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: look up the server's own wiki row first and use its Safe install. If none: copy the entry from https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/mcps into .mcp.json by hand, pin the version, move any token from the URL into an env var, and get a review before real use.

## YOLO install

YOLO (your own risk): skips the per-server review, the pin and the token move.
npx claude-code-templates@latest --mcp <category>/<name>

## Install notes

Ask the user before installing. Most used: context7 15k, @executeautomation/playwright-mcp-server 6.6k (third-party; use the official Playwright MCP row), server-postgres 5.1k, chrome-devtools 4.3k, supabase 4.3k.
