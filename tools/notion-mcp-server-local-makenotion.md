# Notion MCP server (local, makenotion)

- **Type:** MCP
- **Category:** Notion and productivity
- **Official URL:** https://www.npmjs.com/package/@notionhq/notion-mcp-server
- **GitHub repo:** https://github.com/makenotion/notion-mcp-server @ cf16e5c (2026-10-29; npm 2.6.1; MIT)
- **Price:** Free (MIT, npm, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @cf16e5c (2026-12-02): safe with fixes. No telemetry in src. It holds a Notion integration token with every capability you grant (README.md:327); fix: a separate integration with read-only content capability, shared only to the pages it needs, token in NOTION_TOKEN as a secret. Skip is for fit and lack of support, not risk.

## Safe install

Safe install (fixes applied):
Claude Code: claude mcp add notionApi -e NOTION_TOKEN=<secret> -- npx -y @notionhq/notion-mcp-server@2.6.1 (read-only integration, shared to named pages only). Prefer the Notion connector instead.

## YOLO install

YOLO (your own risk): skips the read-only integration and the pin.
claude mcp add notionApi -e NOTION_TOKEN=<token> -- npx -y @notionhq/notion-mcp-server

## Install notes

Ask the user before installing. Remote Notion MCP docs: https://developers.notion.com/docs/mcp
