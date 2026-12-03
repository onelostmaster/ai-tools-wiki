# roblox-reels-skill (playlikemen)

- **Type:** skill
- **Category:** generating videos, 3D and games
- **Official URL:** https://playlikemen.github.io/roblox-reels-skill/
- **GitHub repo:** https://github.com/playlikemen/roblox-reels-skill @ fd5397d (MIT; plugin v1.1.0; bundles 5 third-party MIT skills)
- **Price:** Free, MIT (LICENSE, checked 2026-12-02); ElevenLabs voice in cartoon-3d-short uses your credits
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

the wiki code read @fd5397d (2026-12-02): safe with fixes. Scripts run only local tools (ffmpeg, Remotion, Python); the preview server binds 127.0.0.1 (templates/reels-site/server.mjs:19). Risks and fixes: 1) install.sh pulls the latest main on every run (install.sh:11); fix: clone and copy at the pinned commit. 2) The three MP3s in skills/roblox-reels/assets/audio have no licence (THIRD_PARTY_NOTICES.md "Audio"); fix: delete them and use CC0 sounds (SFX Kit) or your own. 3) cartoon-3d-short's eleven_voice.py sends each script line to api.elevenlabs.io and spends credits, reading ELEVENLABS_API_KEY from the environment or a .env file (templates/scripts/eleven_voice.py:32-45); fix: use the local Kokoro voice (roblox-reels/scripts/tts.py), or keep the key in an environment variable and never in .env. 4) minecraft-story/scripts/install.mjs writes sub-agents with PreToolUse hooks into ~/.claude/agents (install.mjs:14-26, agents/*.md:6-11); fix: run it with --dry first and use --dest .claude/agents inside the project. 5) template package.json uses ^ version ranges; fix: npm install --ignore-scripts --save-exact.

## Safe install

Safe install (fixes applied):
Claude Code: git clone https://github.com/playlikemen/roblox-reels-skill, git -C roblox-reels-skill checkout fd5397d, copy only the skills you want into the project's .claude/skills (not install.sh). Delete skills/roblox-reels/assets/audio/*.mp3 and use CC0 audio. Use the local Kokoro voice; skip eleven_voice.py or keep ELEVENLABS_API_KEY in an environment variable. For minecraft-story: node scripts/install.mjs --dry, then --dest .claude/agents. In templates: npm install --ignore-scripts --save-exact. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin, the audio swap, the key rule and the agent-folder rule.
curl -fsSL https://raw.githubusercontent.com/playlikemen/roblox-reels-skill/main/install.sh | bash, or /plugin marketplace add playlikemen/roblox-reels-skill then /plugin install roblox-reels@roblox-reels.

## Install notes

Safe, but ask the user before installing.
Claude Code skills; needs Node 20+, Python and ffmpeg on the PC. Video-game themed (Roblox and Minecraft are their owners' trademarks; the project is not affiliated, THIRD_PARTY_NOTICES.md).
