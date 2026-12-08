# claude-stickman-shorts (SyedBahjat)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/SyedBahjat/claude-stickman-shorts
- **GitHub repo:** https://github.com/SyedBahjat/claude-stickman-shorts @ 2fb64aa (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-07

## Safety reason

Claude code read @2fb64aa (2026-12-07): no hooks; package-lock.json committed and Remotion pinned to 4.0.539 (package.json:15-21). Voice goes to TTS_URL, default a local server at localhost:3900 (scripts/voiceover.mjs:29, scripts/audio/voice_takes.py:21); TTS_API_KEY is sent only to the TTS_URL you set (voiceover.mjs:73). Fix: requirements.txt:1-2 are unpinned, so pin numpy and scipy. Faceless-channel tool.

## Safe install

Safe install (fixes applied): Windows with Node 18+, ffmpeg, Python 3: git clone https://github.com/SyedBahjat/claude-stickman-shorts my-shorts, git checkout 2fb64aa, npm ci (lockfile), pip install "numpy>=1.26,<3" "scipy>=1.11,<2" in a venv, open Claude Code in the folder (skill in .claude/skills). Keep TTS_URL on a local TTS server, or a provider you trust with a spend-capped TTS_API_KEY. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit, lockfile and version pins: /plugin install stickman-shorts@claude-stickman-shorts, npm install and pip install -r requirements.txt.

## Install notes

Reviewed @2fb64aa (Claude, 2026-12-07): use the Safe install. Remotion stick-figure 'You Decide' story shorts for YouTube Shorts, TikTok and Reels.
