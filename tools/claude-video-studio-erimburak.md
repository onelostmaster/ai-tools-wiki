# Claude Video Studio (erimburak)

- **Type:** app
- **Category:** editing, generating videos
- **Official URL:** https://github.com/erimburak/claude-video-studio
- **GitHub repo:** https://github.com/erimburak/claude-video-studio @ e0e98db (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-03); the Claude part uses your Claude plan
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-03

## Safety reason

the wiki code read @e0e98db (2026-12-03): safe with fixes. No npm packages (studio/package.json has no dependencies). The server listens on 127.0.0.1 only and refuses other Host headers and cross-site writes (studio/server.js:94-95,192); notes and frames stay in each video's .studio folder. The MCP server (.mcp.json, studio/mcp.js) only calls that local API and opens the browser (mcp.js:12-17,63-65). Risks and fixes: 1) rendering opens each video's index.html in headless Chrome with a local remote-debugging port (studio/lib/render.js:19-21), so any page it renders runs as code; fix: keep only videos you or Claude wrote in the watched folders (videos/ and finished/, server.js:19). 2) No release or pin; fix: clone at e0e98db.

## Safe install

Safe install (fixes applied):
Windows + Claude Code: git clone https://github.com/erimburak/claude-video-studio, git -C claude-video-studio checkout e0e98db; needs Node 22+ and ffmpeg (winget install Gyan.FFmpeg). Start with studio/Studio.cmd, open Claude Code in that folder and allow only the studio MCP tools. Watch only folders with videos you made; never add a downloaded index.html to the watched folders. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin and the own-videos-only rule.
git clone https://github.com/erimburak/claude-video-studio and add any folder in Settings.

## Install notes

Safe, but ask the user before installing.
Local app (Node 22+, ffmpeg, Chrome or Edge for renders) with a project MCP server for Claude Code; no npm install.
