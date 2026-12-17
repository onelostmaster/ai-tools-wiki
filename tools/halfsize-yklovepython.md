# halfsize (YKLovePython)

- **Type:** CLI
- **Category:** editing, video
- **Official URL:** https://YKLovePython.github.io/halfsize/
- **GitHub repo:** https://github.com/YKLovePython/halfsize @ ad89e7c (MIT)
- **Price:** Free, MIT (github.com, checked 2026-11-16)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-16

## Safety reason

Claude code read @ad89e7c (2026-12-16): local FFmpeg wrapper, no telemetry; its one download is --fix (sha256-checked FFmpeg, src/fix.mjs:19-40). Fixes: optional ffmpeg-static runs an install script that downloads a binary (package.json:61-64), so skip npm and set HALFSIZE_FFMPEG to your own FFmpeg; --web serves 127.0.0.1 with no Origin check (src/server.mjs:232-506), so use the CLI or MCP; --install-menu writes HKCU keys (src/winmenu.mjs:80-89).

## Safe install

Safe install (fixes applied): Windows (Node 18+): winget install Gyan.FFmpeg. git clone https://github.com/YKLovePython/halfsize, git checkout ad89e7c; no npm install needed (no runtime dependencies). Set HALFSIZE_FFMPEG and HALFSIZE_FFPROBE to the winget ffmpeg.exe and ffprobe.exe, and HALFSIZE_NO_PROMO=1. Run node bin\\halfsize.mjs video.mp4 --to 20mb on copies of your videos. Claude Code MCP: claude mcp add halfsize -- node <clone>\\bin\\halfsize.mjs --mcp. Skip --web, --fix and --install-menu. Android: no.

## YOLO install

YOLO (your own risk): skips the clone and your own FFmpeg: npx halfsize@latest video.mp4 --to 20mb (npm also downloads ffmpeg-static's prebuilt FFmpeg).

## Install notes

Reviewed @ad89e7c (Claude, 2026-12-16): use the Safe install. Compresses a video to an exact size (Discord 20 MB, WhatsApp 16 MB) with local FFmpeg and checks VMAF/SSIM.
