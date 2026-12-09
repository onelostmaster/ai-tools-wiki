# claude-video-effects (Vibha-Ramprakash)

- **Type:** skill
- **Category:** editing, generating videos
- **Official URL:** https://github.com/Vibha-Ramprakash/claude-video-effects
- **GitHub repo:** https://github.com/Vibha-Ramprakash/claude-video-effects @ 0d0b3aa (PolyForm Noncommercial 1.0.0, LICENSE file)
- **Price:** Free for non-commercial use only, PolyForm Noncommercial 1.0.0 (LICENSE:1-8, checked 2026-12-08)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-08

## Safety reason

Claude code read @0d0b3aa (2026-12-08): no hooks, keys or network calls in scripts/fx.py (ffmpeg as argument lists, fx.py:2281-2290). Fixes: requirements.txt:1-4 are unpinned and scripts/words.py:21 pip-installs faster-whisper on first use, so install all of them up front with a date bound (below). Bundled models are MIT and Apache-2.0 (models/NOTICE.md). Licence is non-commercial (LICENSE:1-8).

## Safe install

Safe install (fixes applied): Windows: git clone https://github.com/Vibha-Ramprakash/claude-video-effects %USERPROFILE%\.claude\\skills\\effects, git checkout 0d0b3aa; in that folder: uv venv .venv, then uv pip install -p .venv --exclude-newer 2026-12-08 -r requirements.txt faster-whisper (so setup.sh and words.py find everything installed); ffmpeg via winget install ffmpeg. Non-commercial use only. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and date-bounded install: clone main into ~/.claude/skills/effects and let the skill install what it wants.

## Install notes

Reviewed @0d0b3aa (Claude, 2026-12-08): use the Safe install. 56 video effects (text behind subject, glitch, captions) on your own footage; non-commercial licence.
