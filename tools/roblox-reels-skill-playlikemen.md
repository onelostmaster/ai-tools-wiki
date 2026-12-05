# roblox-reels-skill (playlikemen)

- **Type:** skill
- **Category:** generating videos, 3D and games
- **Official URL:** https://playlikemen.github.io/roblox-reels-skill/
- **GitHub repo:** https://github.com/playlikemen/roblox-reels-skill @ fd5397d (MIT; plugin v1.1.0; bundles 5 third-party MIT skills)
- **Price:** Free, MIT (LICENSE, checked 2026-12-02); ElevenLabs voice in cartoon-3d-short uses your credits
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-04

## Safety reason

the wiki code read @fd5397d (2026-12-02): safe with fixes. Fixes: install.sh pulls main every run (install.sh:11), so copy at fd5397d; 3 bundled MP3s have no licence (THIRD_PARTY_NOTICES.md), so delete them; eleven_voice.py sends lines to ElevenLabs with ELEVENLABS_API_KEY from env or .env (cartoon-3d-short/templates/scripts/eleven_voice.py:32-45), so use local Kokoro or an env var; install.mjs writes hooked agents to ~/.claude/agents (:14-26), so use --dest .claude/agents.

## Safe install

Safe install (fixes applied):
Claude Code: git clone https://github.com/playlikemen/roblox-reels-skill, git -C roblox-reels-skill checkout fd5397d, copy only the skills you want into the project's .claude/skills (not install.sh). Delete skills/roblox-reels/assets/audio/*.mp3 and use CC0 audio. Use the local Kokoro voice; skip eleven_voice.py or keep ELEVENLABS_API_KEY in an environment variable. For minecraft-story: node scripts/install.mjs --dry, then --dest .claude/agents. In templates: npm install --ignore-scripts --save-exact. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin, the audio swap, the key rule and the agent-folder rule.
curl -fsSL https://raw.githubusercontent.com/playlikemen/roblox-reels-skill/main/install.sh | bash, or /plugin marketplace add playlikemen/roblox-reels-skill then /plugin install roblox-reels@roblox-reels.

## Install notes

Safe, but ask the user before installing.
Claude Code skills; needs Node 20+, Python and ffmpeg on the PC. Video-game themed (Roblox and Minecraft are their owners' trademarks; the project is not affiliated, THIRD_PARTY_NOTICES.md).
