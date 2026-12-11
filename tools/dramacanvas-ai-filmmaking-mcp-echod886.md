# dramacanvas-ai-filmmaking-mcp (echoD886)

- **Type:** MCP
- **Category:** generating videos
- **Official URL:** https://github.com/echoD886/dramacanvas-ai-filmmaking-mcp
- **GitHub repo:** https://github.com/echoD886/dramacanvas-ai-filmmaking-mcp @ 0c536f3 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-05)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-10

## Safety reason

Claude code read @0c536f3 (2026-12-10): no code, only MCP configs for the paid hosted DramaCanvas service (README:5). configs/claude-code.sh:5 runs claude mcp add with the key expanded into the header, which saves the raw key in your Claude config. Fix: put the server in a project .mcp.json with the header as Bearer $\{DRAMACANVA_API_KEY\} (Claude Code expands env vars there, code.claude.com/docs/en/mcp) and set the key in your shell.

## Safe install

Safe install (fixes applied): Claude Code: in one project's .mcp.json add server dramacanva, type http, url https://dramacanva.com/api/mcp, header Authorization: Bearer $\{DRAMACANVA_API_KEY\}; set DRAMACANVA_API_KEY in your user environment (never in chat, never typed into claude mcp add). Use a key you can revoke at dramacanva.com/access-keys. Android: no.

## YOLO install

YOLO (your own risk): skips the env-var header: run configs/claude-code.sh as written, which stores the raw key in your Claude config.

## Install notes

Reviewed @0c536f3 (Claude, 2026-12-10): use the Safe install. Hosted AI filmmaking MCP (scripts, storyboards, shots) on DramaCanvas credits.
