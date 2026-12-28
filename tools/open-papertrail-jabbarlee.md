# open-papertrail (jabbarlee)

- **Type:** skill
- **Category:** generating videos, voice and audio
- **Official URL:** https://github.com/jabbarlee/open-papertrail
- **GitHub repo:** https://github.com/jabbarlee/open-papertrail @ ec46ea8 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-13)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-27

## Safety reason

Claude code read @ec46ea8 (2026-12-27): renders in headless Chrome on 127.0.0.1 (core/render.ts:75), local Kokoro voice (tts.ts:55); no telemetry or keys. Fixes: README.md:27 says npm install, so use npm ci from the lockfile (it still runs the 5 allowScripts installs); setup:chrome takes chrome-headless-shell@stable (package.json:15), so use your own Chrome; the Qwen voice server is Mac-only with fastapi>= (requirements.txt), so skip it.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 20+, Google Chrome): git clone https://github.com/jabbarlee/open-papertrail, git checkout ec46ea8, open Claude Code in that folder (its skills are in .claude\\skills\). Run npm ci (lockfile), then npm run doctor. Skip npm run setup:chrome and voice:setup; use the Kokoro voice. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: npm install, npm run setup:chrome and npm run voice:setup.

## Install notes

Reviewed @ec46ea8 (Claude, 2026-12-27): use the Safe install. Claude Code writes and directs short vertical explainer videos drawn in code, with free local voices (Kokoro everywhere, Qwen on Apple Silicon only). First run downloads the Kokoro and Whisper models from Hugging Face.
