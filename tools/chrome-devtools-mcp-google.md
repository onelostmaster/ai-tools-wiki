# Chrome DevTools MCP (Google)

- **Type:** MCP
- **Category:** developer tools, building a site
- **Official URL:** https://www.npmjs.com/package/chrome-devtools-mcp
- **GitHub repo:** https://github.com/ChromeDevTools/chrome-devtools-mcp @ 7f09037 (2026-12-02; npm 1.15.0, gitHead 73a2583; Apache-2.0)
- **Price:** Free (Apache-2.0, npm, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @7f09037 (2026-12-02): safe with fixes. Usage statistics to Google on by default (README.md:41-55; fix --no-usage-statistics or CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1). Performance tools send trace URLs to the CrUX API (README.md:35; fix --no-performance-crux). Update checks (README.md:57; fix CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1). The agent sees the whole browser profile; fix --isolated.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: claude mcp add chrome-devtools -e CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1 -- npx -y chrome-devtools-mcp@1.15.0 --no-usage-statistics --no-performance-crux --isolated

## YOLO install

YOLO (your own risk): skips the stats, CrUX and update-check opt-outs, the isolated profile and the pin.
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest

## Install notes

Ask the user before installing. Needs Chrome or Chrome for Testing. Options list: README "Configuration Guide".
