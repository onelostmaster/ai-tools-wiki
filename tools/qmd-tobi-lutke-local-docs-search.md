# QMD (Tobi Lutke local docs search)

- **Type:** CLI
- **Category:** research, developer tools
- **Official URL:** https://github.com/tobi/qmd
- **GitHub repo:** https://github.com/tobi/qmd @ efce8a2 (main, 2026-12-18; MIT; npm @tobilu/qmd 2.9.0)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @efce8a2: safe with fixes. All models run locally from Hugging Face GGUF files (src/llm.ts:289-290). A remote reranker is used only if you set a typesafe: or http model (src/jev.ts:6,27-29); fix: leave QMD_RERANK_MODEL unset. MCP HTTP binds localhost unless QMD_HOST is set (src/mcp/server.ts:1990); fix: leave QMD_HOST unset. npx without a version pulls latest; fix: pin 2.9.0.

## Safe install

Safe install (fixes applied):
npm install -g @tobilu/qmd@2.9.0
Leave QMD_HOST and QMD_RERANK_MODEL unset (local models, localhost only).
Index only folders meant for agents: qmd collection add <folder> --name <name>, then qmd embed.
Claude Code MCP: claude mcp add qmd -- qmd mcp

## YOLO install

YOLO (your own risk): skips the version pin and the localhost and local-model rules.
npx @tobilu/qmd mcp

## Install notes

Ask the user before installing. Not test-run. First qmd embed downloads about 1 GB of models. Full review: reviews.md in the wiki project files.
