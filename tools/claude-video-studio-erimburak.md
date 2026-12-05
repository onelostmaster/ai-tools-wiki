# Claude Video Studio (erimburak)

- **Type:** app
- **Category:** editing, generating videos
- **Official URL:** https://github.com/erimburak/claude-video-studio
- **GitHub repo:** https://github.com/erimburak/claude-video-studio @ e0e98db (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-03); the Claude part uses your Claude plan
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-04

## Safety reason

the wiki code read @e0e98db (2026-12-03): safe with fixes. No npm packages; the server binds 127.0.0.1 and refuses other hosts and cross-site writes (studio/server.js:94-95,192); the MCP only calls that API (studio/mcp.js:12-17). Risk: renders run each video's index.html in headless Chrome with a local debug port (studio/lib/render.js:19-21); fix: watch only folders with videos you made. No release; fix: pin e0e98db.

## Safe install

Safe install (fixes applied):
Windows + Claude Code: git clone https://github.com/erimburak/claude-video-studio, git -C claude-video-studio checkout e0e98db; needs Node 22+ and ffmpeg (winget install Gyan.FFmpeg). Start with studio/Studio.cmd, open Claude Code in that folder and allow only the studio MCP tools. Watch only folders with videos you made; never add a downloaded index.html to the watched folders. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin and the own-videos-only rule.
git clone https://github.com/erimburak/claude-video-studio and add any folder in Settings.

## Install notes

Safe, but ask the user before installing.
Local app (Node 22+, ffmpeg, Chrome or Edge for renders) with a project MCP server for Claude Code; no npm install.
