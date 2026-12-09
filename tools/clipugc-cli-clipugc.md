# ClipUGC CLI (clipugc)

- **Type:** plugin
- **Category:** generating videos, social posting
- **Official URL:** https://clipugc.com
- **GitHub repo:** https://github.com/clipugc/ClipUGC-CLI @ 51ba466 (MIT; npm clipugc 1.4.2)
- **Price:** CLI free, MIT; ClipUGC API keys need a paid Professional or Business plan, the hosted MCP has a free plan (README, checked 2026-12-08)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-08

## Safety reason

Claude code read @51ba466 (2026-12-08): a client for the paid ClipUGC service (src/utils/config.ts:9); all rendering happens on their servers. clipugc auth login saves your API key in ~/.config/clipugc/config.json with default file permissions (config.ts:6-7,53-56); fix: skip auth login and set CLIPUGC_API_KEY in your shell instead (config.ts:79). Fix: npm install -g clipugc@1.4.2 --ignore-scripts.

## Safe install

Safe install (fixes applied): Windows with Node 20+: npm install -g clipugc@1.4.2 --ignore-scripts; set CLIPUGC_API_KEY in your user environment (never run clipugc auth login, never paste the key in chat). Claude Code skills: git clone https://github.com/clipugc/ClipUGC-CLI, git checkout 51ba466, copy its .claude/skills into one project. Android: no.

## YOLO install

YOLO (your own risk): skips the version pin and env-var key: npm install -g clipugc, clipugc auth login, /plugin marketplace add clipugc/ClipUGC-CLI.

## Install notes

Reviewed @51ba466 (Claude, 2026-12-08): use the Safe install. Makes AI-influencer UGC ads for mobile apps on ClipUGC's servers.
