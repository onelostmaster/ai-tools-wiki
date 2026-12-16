# rea-video (video breakdown skill)

- **Type:** skill
- **Category:** video analysis, generating videos
- **Official URL:** https://github.com/JuneYaooo/rea-video
- **GitHub repo:** https://github.com/JuneYaooo/rea-video @ c0270c4 (main, 2026-12-15; Apache-2.0; pyproject 0.1.0)
- **Price:** Free (Apache-2.0, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @c0270c4: safe with fixes. With --vlm or prefs vlm=on it uploads clips to Gemini with GEMINI_API_KEY or GOOGLE_API_KEY (rea_video/cli.py:96; gemini.py:30); fix: run with --no-vlm, keep those keys out of its shell. Separator models download on first run with a SHA-256 check (effects.py:11,29). REA_VLM_VIDEO_READER=agy drives Google's agy CLI on your sign-in (agy.py:1-9); fix: leave it unset.

## Safe install

Safe install (fixes applied):
Needs ffmpeg and Python 3.10 to 3.14. git clone https://github.com/JuneYaooo/rea-video && git -C rea-video checkout c0270c4ab1601bf00659d55d184e5086bb0fe62f
Read scripts/install_skill.sh, then run bash rea-video/scripts/install_skill.sh (Windows: Git Bash); it makes a venv, installs the CLI and links the skill.
Run every breakdown with --no-vlm and keep prefs vlm off; keep GEMINI_API_KEY, GOOGLE_API_KEY and REA_VLM_* out of that shell; leave REA_VLM_VIDEO_READER unset. Without a VLM the agent reads the frames itself.

## YOLO install

YOLO (your own risk): skips the commit pin and the no-VLM rule.
git clone https://github.com/JuneYaooo/rea-video && bash rea-video/scripts/install_skill.sh

## Install notes

Ask the user before installing. Not test-run. Python deps are version ranges, not pins (pyproject.toml). Faceless video tool: flagged for the user. Full review: reviews.md in the wiki project files.
