# SFX Kit (wyzowl)

- **Type:** dataset
- **Category:** voice and audio, generating videos
- **Official URL:** https://huggingface.co/datasets/wyzowl/sfx-kit
- **GitHub repo:** https://github.com/wyzowl/sfx-kit @ 92780e7 (CC0 1.0)
- **Price:** Free, CC0 1.0 (LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

the wiki read @92780e7 (2026-12-02): safe, no fix needed. The repo holds only data: 320 WAV files, sounds.json, sounds.schema.json, analysis.json, catalogue.md, GUIDE.md and README.md; no scripts, no install step, no network calls (file list at the pinned commit). Licence is CC0 1.0 (LICENSE:1-3, README.md:9), so no credit is needed in videos.

## Safe install

Safe install (fixes applied):
Claude Code, Windows, Hermes: git clone https://github.com/wyzowl/sfx-kit, then git -C sfx-kit checkout 92780e7, and point the agent at GUIDE.md and sounds.json. Data only, nothing to run. claude.ai, Android: not needed.

## YOLO install

YOLO (your own risk): skips the pinned commit.
git clone https://github.com/wyzowl/sfx-kit and use the latest main.

## Install notes

Safe, but ask the user before installing.
Plain files: clone the repo or download the Hugging Face dataset; agents read GUIDE.md, catalogue.md and sounds.json.
