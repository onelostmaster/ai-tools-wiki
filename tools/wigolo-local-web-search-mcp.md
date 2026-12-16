# wigolo (local web search MCP)

- **Type:** MCP
- **Category:** research, scraping
- **Official URL:** https://github.com/KnockOutEZ/wigolo
- **GitHub repo:** https://github.com/KnockOutEZ/wigolo @ 71c2d61 (main, 2026-12-14; AGPL-3.0 with a paid commercial licence; npm wigolo 0.4.0)
- **Price:** Free under AGPL-3.0; commercial licence priced by company size (LICENSING.md, checked 2026-12-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @71c2d61: safe with fixes. Research synthesis picks any ANTHROPIC, OPENAI, GEMINI or GROQ key found in the environment and sends fetched pages to it (src/integrations/cloud/llm/select.ts:46-48); fix: set those keys and GOOGLE_API_KEY empty in the server env. Telemetry is off unless WIGOLO_TELEMETRY=1 (src/cli/telemetry.ts:22-23). npx with no version pulls latest; fix: pin wigolo@0.4.0.

## Safe install

Safe install (fixes applied):
Claude Code: claude mcp add wigolo -e ANTHROPIC_API_KEY= -e OPENAI_API_KEY= -e GEMINI_API_KEY= -e GOOGLE_API_KEY= -e GROQ_API_KEY= -- npx -y wigolo@0.4.0
Other MCP clients: command npx, args ["-y","wigolo@0.4.0"], env with those 5 keys set to empty strings.
Leave WIGOLO_TELEMETRY unset. Add the server by hand as above instead of `npx wigolo init --agents=...`, which wires your agents' configs (README:52).

## YOLO install

YOLO (your own risk): skips the empty key vars and the version pin.
npx wigolo init --agents=claude-code

## Install notes

Ask the user before installing. Not test-run. Commercial use needs the paid licence (LICENSING.md). Full review: reviews.md in the wiki project files.
