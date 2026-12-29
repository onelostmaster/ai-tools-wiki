# mrpaidsocial-video-editor-agent (mrpaidsocial)

- **Type:** skill
- **Category:** editing, voice and audio
- **Official URL:** https://github.com/mrpaidsocial/mrpaidsocial-video-editor-agent
- **GitHub repo:** https://github.com/mrpaidsocial/mrpaidsocial-video-editor-agent @ 81a8eea (no license listed)
- **Price:** Free on GitHub, no license listed (github.com, checked 2026-11-13); ElevenLabs is a separate paid service (price not checked)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-28

## Safety reason

Claude code read @81a8eea (2026-12-28): local review server on 127.0.0.1 (serve-review.py:133); no telemetry. Fixes: setup.py:162 installs hyperframes unpinned, so pin 0.10.58; --install-system runs brew or sudo apt-get (setup.py:130-134), so leave it off; video-review-canvas uploads cuts to here.now, so review locally; ElevenLabs, Arcads, Gemini, OpenAI and TypeSafe (jev.ts:16, sends frames) bill, so set only the keys you mean to use.

## Safe install

Safe install (fixes applied): Claude Code on your PC (ffmpeg, Node 20+, Python 3): git clone https://github.com/mrpaidsocial/mrpaidsocial-video-editor-agent, git checkout 81a8eea, open Claude Code in that folder. Run bash scripts/setup.sh --lane demo --dry-run first, then without --dry-run (never --install-system). For HyperFrames: npm install --prefix tools/hyperframes --ignore-scripts --save-exact hyperframes@0.10.58 with HYPERFRAMES_NO_TELEMETRY=1. Copy .env.example to .env with only the keys you want; review with python scripts/serve-review.py --directory <review folder>, not video-review-canvas. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: bash scripts/setup.sh --demo --install-system, all API keys set, and here.now review links.

## Install notes

Reviewed @81a8eea (Claude, 2026-12-28): use the Safe install. A Claude Code video-editing pack for talking-head ads and reels: hook splits, B-roll, captions, sound design, QA and CapCut export, with paid AI services optional.
