# explainer-skill (jdrurka)

- **Type:** skill
- **Category:** generating videos, voice and audio
- **Official URL:** https://github.com/jdrurka/explainer-skill
- **GitHub repo:** https://github.com/jdrurka/explainer-skill @ 56f95a6 (MIT)
- **Price:** Free, MIT (github.com, checked 2026-11-16); Fish Audio voice is a separate paid service (price not checked)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-11

## Safety reason

Claude code read @56f95a6 (2026-12-11): no hooks; the only network call is Fish Audio TTS (scripts/fish-voiceover.mjs:108) with FISH_API_KEY, which it also loads from a .env file in the skill folder (fish-voiceover.mjs:36-45). Fixes: set the key in your shell, not a .env file; SKILL.md:27-29 runs npx create-video@latest unpinned, so pin 4.0.549. README Fish links carry an affiliate code (README:4).

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 20+, ffmpeg): git clone https://github.com/jdrurka/explainer-skill, git checkout 56f95a6, copy it to one project's .claude\\skills\\explainer-video\. Set FISH_API_KEY in your user environment (no .env file, never in chat). When it scaffolds, use npx create-video@4.0.549 --yes --blank instead of @latest. Android: no.

## YOLO install

YOLO (your own risk): skips the pins and env-var key: npx skills add jdrurka/explainer-skill -g -a claude-code, key in a .env file.

## Install notes

Reviewed @56f95a6 (Claude, 2026-12-11): use the Safe install. Voiced explainer videos: Fish Audio narration plus Remotion scenes timed to each word.
