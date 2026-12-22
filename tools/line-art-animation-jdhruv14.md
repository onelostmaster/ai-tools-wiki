# line-art-animation (JDhruv14)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/JDhruv14/line-art-animation
- **GitHub repo:** https://github.com/JDhruv14/line-art-animation @ f9be468 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Claude code read @f9be468 (2026-12-21): no hooks or telemetry; the bundled MCP server only lists and reads its own kit files from a fixed allow-list (mcp/server.mjs:8-14,78-90), with no network or writes. Fixes: capture.ts starts Chrome with --remote-debugging-port on 127.0.0.1 (scripts/capture.ts:37), so capture only your own pages; the preview uses ^ ranges in package.json, so install from the lockfile with npm ci --ignore-scripts.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 22.18+, Chrome, ffmpeg): git clone https://github.com/JDhruv14/line-art-animation, git checkout f9be468, then claude plugin marketplace add <clone path> and claude plugin install line-art-animation@line-art-animation-kit (the MCP server needs no npm install). For the preview: npm ci --ignore-scripts in the clone. Capture only pages you wrote. Android: no.

## YOLO install

YOLO (your own risk): skips the pin and the lockfile: plugin from the default branch and npm install.

## Install notes

Reviewed @f9be468 (Claude, 2026-12-21): use the Safe install. Ink-on-paper SVG animations from a TypeScript kit, captured to frames and MP4.
