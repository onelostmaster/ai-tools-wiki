# motion-promo-reels (david-d2c2)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/david-d2c2/motion-promo-reels
- **GitHub repo:** https://github.com/david-d2c2/motion-promo-reels @ 3a6a125 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-05)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-23

## Safety reason

Claude code read @3a6a125 (2026-12-23): Node + Puppeteer + ffmpeg, voice off by default (locucion.json:3 "ninguna"); no telemetry. Fixes: install.sh:40 fetches the latest release zip and --force deletes the old copy (install.sh:74), so clone at 3a6a125; package.json takes puppeteer-core ^23.11.1, so pin it exactly; voz.js:215 runs a shell command from locucion.json and voz.js:70 pip-installs Piper unpinned, so keep proveedor ninguna.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 18+, ffmpeg, Python 3 with numpy and scipy, Chrome or Edge): git clone https://github.com/david-d2c2/motion-promo-reels, git checkout 3a6a125, copy the folder into one project's .claude\\skills\\motion-promo-reels (skip install.sh). In each new reel folder: npm install --ignore-scripts --save-exact puppeteer-core@23.11.1. Keep "proveedor": "ninguna" in locucion.json. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: curl -fsSL https://raw.githubusercontent.com/david-d2c2/motion-promo-reels/main/install.sh | bash, then npm install and any voice provider.

## Install notes

Reviewed @3a6a125 (Claude, 2026-12-23): use the Safe install. Makes product and personal-brand promo reels (9:16 and 16:9) in code, with optional voice-over; Spanish docs and templates.
