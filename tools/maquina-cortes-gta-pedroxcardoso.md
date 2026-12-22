# maquina-cortes-gta (pedroxcardoso)

- **Type:** skill
- **Category:** editing, 3D and games
- **Official URL:** https://github.com/pedroxcardoso/maquina-cortes-gta
- **GitHub repo:** https://github.com/pedroxcardoso/maquina-cortes-gta @ 4381b0c (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-13)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Claude code read @4381b0c (2026-12-21): Remotion 4.0.543 (pinned) and local whisper.cpp; no telemetry. Fixes: install.sh deletes and replaces ~/.claude/skills/maquina-cortes-gta and sound-effects (install.sh:11,17), so copy by hand; setup.mjs:121 runs npm install, so use --ignore-scripts; buscar-imagens.mjs:15-34 downloads any image Google returns, so leave GOOGLE_API_KEY unset; SFX spend ElevenLabs credits (gerar-paleta-sfx.mjs:22).

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 22+, ffmpeg): git clone https://github.com/pedroxcardoso/maquina-cortes-gta, git checkout 4381b0c, copy skills\\maquina-cortes-gta (and skills\\sound-effects only if you want SFX) into one project's .claude\\skills\\ (skip install.sh). In its template folder: npm install --ignore-scripts, then run node scripts\\setup.mjs only after reading it (it downloads Chrome headless shell and a whisper model). Leave GOOGLE_API_KEY unset and use your own images; set ELEVENLABS_API_KEY as a user environment variable only if you want generated SFX. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: bash install.sh (or install.ps1), which replaces both skill folders and runs setup with npm install.

## Install notes

Reviewed @4381b0c (Claude, 2026-12-21): use the Safe install. Cuts a streamer or podcast video into vertical GTA 6 Shorts with word-by-word captions, built in Remotion.
