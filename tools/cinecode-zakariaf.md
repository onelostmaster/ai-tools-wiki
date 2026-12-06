# cinecode (zakariaf)

- **Type:** plugin
- **Category:** generating videos
- **Official URL:** https://zakaria.dev/cinecode/
- **GitHub repo:** https://github.com/zakariaf/cinecode @ ccf3491 (MIT)
- **Price:** Free on GitHub, MIT (LICENSE file, checked 2026-12-05); Gemini TTS billed by Google only if you voice lines
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-05

## Safety reason

Claude code read @ccf3491 (2026-12-05; 117 files changed since cb25669). No hooks; only network call is Gemini TTS when GEMINI_API_KEY is set (engine/audio/voice.mjs:18,366); fix: leave it unset for silent films or use a spend-capped key. Subprocesses are ffmpeg and node only (engine/render/encode.mjs:55). cinecode setup runs npm install (engine/render/cli.mjs:171); fix: run npm ci --omit=dev on the committed package-lock.json instead.

## Safe install

Safe install (fixes applied): Windows with Node 20+ and ffmpeg on PATH: git clone https://github.com/zakariaf/cinecode, git checkout ccf3491, npm ci --omit=dev in the folder (lockfile pins @napi-rs/canvas 1.1.0), open Claude Code there; skills load from .claude/skills. No GEMINI_API_KEY unless you want voices, and then a spend-capped key set in your shell, never in chat. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and lockfile install: add it as a Claude Code plugin from main and let cinecode setup run npm install.

## Install notes

Reviewed @ccf3491 (Claude, 2026-12-05): use the Safe install. Code-drawn animated films from a storyboard; only voices use a cloud model.
