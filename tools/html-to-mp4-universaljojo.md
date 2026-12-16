# html-to-mp4 (Universaljojo)

- **Type:** app
- **Category:** generating videos
- **Official URL:** https://github.com/Universaljojo/html-to-mp4
- **GitHub repo:** https://github.com/Universaljojo/html-to-mp4 @ ce5aea0 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-25)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Claude code read @ce5aea0 (2026-12-15): records a local HTML page with Playwright, then ffmpeg (template/record.mjs:33-42,68-71); no hooks, keys or network calls of its own. Fixes: Chromium starts with --disable-web-security (record.mjs:33), so record only HTML you wrote, with no remote scripts; package.json takes playwright ^1.59.0, so pin 1.66.0.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 20+, ffmpeg): git clone https://github.com/Universaljojo/html-to-mp4, git checkout ce5aea0, copy it to one project's .claude\\skills\\html-to-mp4\. In each video folder: npm install --save-exact playwright@1.66.0, then npx playwright install chromium. Record only your own local HTML (no remote script tags). Android: no.

## YOLO install

YOLO (your own risk): skips the pin and the local-HTML rule: npm install from template/package.json and record any page.

## Install notes

Reviewed @ce5aea0 (Claude, 2026-12-15): use the Safe install. Records an HTML animation to a 9:16 MP4 with Playwright and ffmpeg.
