# claude-animated-documentary-skill (generalizingai)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/generalizingai/claude-animated-documentary-skill
- **GitHub repo:** https://github.com/generalizingai/claude-animated-documentary-skill @ 70419b1 (MIT)
- **Price:** Free on GitHub, MIT; Remotion license rules apply (README, checked 2026-12-01)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @70419b1 (2026-12-06): one skill plus a Remotion starter, no hooks. The only network call is ElevenLabs text-to-speech in starter/scripts/voice.py:25,38, using ELEVENLABS_API_KEY from your environment. SKILL.md:17 runs npm install although starter/package-lock.json is committed; fix: npm ci, so the locked versions install.

## Safe install

Safe install (fixes applied): Windows: git clone https://github.com/generalizingai/claude-animated-documentary-skill, git checkout 70419b1, copy the animated-documentary folder to %USERPROFILE%\.claude\\skills\\animated-documentary\\ (README.md:12-13); for each film copy starter/ to a new folder and run npm ci there (not npm install). Set ELEVENLABS_API_KEY in your own shell, never in chat; Remotion licence rules apply. claude.ai: zip the same folder and upload it under Skills. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and lockfile install: clone main and run npm install as SKILL.md says.

## Install notes

Reviewed @70419b1 (Claude, 2026-12-06): use the Safe install. Animated documentary films in Remotion with ElevenLabs narration.
