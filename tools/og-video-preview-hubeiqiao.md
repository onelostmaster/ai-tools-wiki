# og-video-preview (hubeiqiao)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/hubeiqiao/og-video-preview
- **GitHub repo:** https://github.com/hubeiqiao/og-video-preview @ 4edc1bf (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-04)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-22

## Safety reason

Claude code read @4edc1bf (2026-12-22): Python, Playwright and ffmpeg run locally; no hooks, MCP, telemetry or keys; its frame server binds 127.0.0.1 (render_frames.py:41). Fixes: npx skills add and /plugin marketplace add track latest main (README.md:40,86), so clone at 4edc1bf; route B's template/og.html:8 loads Google Fonts on each render, so use route A (from-image.html); eval/fetch.py downloads 104 sites' images, so skip eval/.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Python 3, Google Chrome, ffmpeg): git clone https://github.com/hubeiqiao/og-video-preview, git checkout 4edc1bf, copy plugin\\skills\\og-video-preview into one project's .claude\\skills\. In a Python venv: pip install playwright Pillow opencv-python numpy. Use route A (template/from-image.html with your approved image) and skip eval/. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: npx skills add hubeiqiao/og-video-preview (latest main) or /plugin marketplace add hubeiqiao/og-video-preview, and route B with Google Fonts.

## Install notes

Reviewed @4edc1bf (Claude, 2026-12-22): use the Safe install. Turns an approved 1200x630 og:image into a looping silent MP4 og:video that plays in iMessage, Discord and Telegram link previews.
