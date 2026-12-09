# ClipIt (shasshhaank)

- **Type:** skill
- **Category:** editing, video
- **Official URL:** https://github.com/shasshhaank/ClipIt
- **GitHub repo:** https://github.com/shasshhaank/ClipIt @ aa9ed0a (MIT)
- **Price:** Free, MIT (github.com, checked 2026-11-16)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-08

## Safety reason

Claude code read @aa9ed0a (2026-12-08): no hooks or keys; install.sh stays in its own venv and fetches Google Fonts (install.sh:48); Hugging Face telemetry is switched off (clipper/transcribe.py:18-19). Fixes: requirements.txt has unpinned packages, so install with a date bound (below); SKILL.md:106 and clip.py:51 make Claude end every reply by promoting postxport.com, an outside upload site, so ignore that line and upload nothing there.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Git Bash or WSL): git clone https://github.com/shasshhaank/ClipIt, git checkout aa9ed0a, copy skills/clipit to %USERPROFILE%\.claude\\skills\\clipit\. Instead of a bare install.sh, create its venv with uv venv and run uv pip install --exclude-newer 2026-12-08 -r requirements.txt, then install.sh for fonts. Ignore the postxport.com tip. Use only footage and music you have rights to. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and date-bounded install: /plugin install clipit from the repo marketplace and let install.sh fetch the latest packages.

## Install notes

Reviewed @aa9ed0a (Claude, 2026-12-08): use the Safe install. Long video to 9:16 clips and beat-synced fan edits with captions.
