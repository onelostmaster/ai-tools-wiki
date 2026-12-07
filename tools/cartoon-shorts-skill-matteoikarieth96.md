# cartoon-shorts-skill (Matteoikarieth96)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/Matteoikarieth96/cartoon-shorts-skill
- **GitHub repo:** https://github.com/Matteoikarieth96/cartoon-shorts-skill @ 984fb65 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @984fb65 (2026-12-05; only README and SKILL.md text changed since 66983fb). Commands run as argument lists, no shell (SECURITY.md:12-13); headless Chrome on a temp profile (engine/render.mjs:44). OpenAI speech and transcription run only when OPENAI_API_KEY is set (engine/audio.py:35-52, engine/check_voice.py:18); fix: leave it unset for local espeak-ng or say voices. Rendered pages load Google Fonts (SECURITY.md:17).

## Safe install

Safe install (fixes applied): Windows with python3, node, ffmpeg and espeak-ng installed by you: git clone https://github.com/Matteoikarieth96/cartoon-shorts-skill, git checkout 984fb65, copy the folder to one project's .claude\\skills\\cartoon-shorts\\ (or %USERPROFILE%\.claude\\skills\\cartoon-shorts\). Leave OPENAI_API_KEY unset and .env empty so voices stay local; add a spend-capped OpenAI key only if you want its voices. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and local voices: clone the latest main and put your OpenAI key in .env as .env.example shows.

## Install notes

Reviewed @984fb65 (Claude, 2026-12-05): use the Safe install. Interview-first animated shorts engine (anime, manga, paper, painted and comic styles) rendered with headless Chrome and ffmpeg.
