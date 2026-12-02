# claude-video-watch (marques-hue)

- **Type:** skill
- **Category:** video analysis
- **Official URL:** https://github.com/marques-hue/claude-video-watch
- **GitHub repo:** https://github.com/marques-hue/claude-video-watch @ db96950 (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-01); model calls bill your Anthropic or Gemini key
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @db96950 (2026-12-01; video_analyze.py imports, subprocess and provider paths, installer/bin/install.js): safe with fixes. Commands run as argument lists with no shell (video_analyze.py:77-82). VIDEO_PROVIDER defaults to anthropic (video_analyze.py:1285); with gemini the whole video is uploaded to Google's Files API (:876) and deleted after (:921). The npm installer writes the skill into ~/.claude/skills for every project (installer/bin/install.js:67) and your API key into a .env file with mode 600 (install.js:211,224). requirements.txt uses floating versions (>=).

## Safe install

Safe install (fixes applied):
Claude Code (Windows): git clone https://github.com/marques-hue/claude-video-watch, git checkout db96950, copy skills/video-watch into your project's .claude/skills (not the npm installer), make a venv and pip install -r requirements.txt there, keep VIDEO_PROVIDER=anthropic so videos are not uploaded to Google, and keep the key in an environment variable with a spend limit. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin, project scope and the Anthropic-only provider.
npx skills add marques-hue/claude-video-watch (README) with VIDEO_PROVIDER=gemini.

## Install notes

Safe, but ask the user before installing.
Claude Code: copy skills/video-watch into the project; needs ffmpeg and Python.
