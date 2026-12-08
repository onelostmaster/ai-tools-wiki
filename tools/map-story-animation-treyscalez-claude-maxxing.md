# map-story-animation (treyscalez, Claude Maxxing)

- **Type:** skill
- **Category:** generating videos, voice and audio
- **Official URL:** https://trey-masterclass.netlify.app
- **GitHub repo:** No repo. Zip from trey-masterclass.netlify.app/skills/map-story-animation.zip, zip sha256 @40f1916fd813a58d (39,333 bytes, read 2026-12-07; no version, no license file)
- **Price:** Free download (no license file in the zip, checked 2026-12-07: personal use only until the author states a license)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-07

## Safety reason

Code read, zip @40f1916fd813a58d: safe with fixes. 8 files, ASCII only; no network calls, no keys, no hooks. Subprocess only runs ffmpeg (render.py:16,56,83,85). SKILL.md:22-27 curls 5 fonts from google/fonts main, unpinned, and lib.py:213 has no fallback; fix: bundle the 5 fonts pinned at commit 6c1dbe27 into scripts/fonts. SKILL.md:30 installs unpinned packages; fix: pin versions. Zip can change silently; fix: use our sha256-checked copy.

## Safe install

Safe install (fixes applied):
Ready-made: /mnt/project-files/skills-wiki/tool-picks/map-story-animation/map-story-animation-the wiki.zip (sha256 22f1fe8ada33d1e922b199efe49b190584f1f33e4d314f43706432db769a57d9) already has steps 1-3 done; upload it as in step 4.
1. Or start from the wiki's reviewed copy: /mnt/project-files/skills-wiki/tool-picks/map-story-animation/map-story-animation-40f1916f.zip (sha256 40f1916fd813a58d0b3a60dc46c9b8a79b883b067dc9669ce50b861afa78f2ac). Unzip it.
2. Put 5 fonts from google/fonts commit 6c1dbe27dcf7d817d4b62cec033ba77fa8e2a5ec into map-story-animation/scripts/fonts/ as caslon.ttf, caslon_i.ttf, marker.ttf, elite.ttf, anton.ttf (paths in SKILL.md:23-27; OFL and Apache licensed). Delete the curl block in SKILL.md:21-28.
3. In SKILL.md:30 replace 'Install anything missing' with: pip install numpy==2.5.5 opencv-python-headless==4.14.0.94 pillow==13.0.0 (latest on PyPI 2026-12-07; OpenCV kept on 4.x; render not test-run).
4. Zip the map-story-animation folder (folder at the zip root). claude.ai: Customize > Skills > upload. Claude Code: unzip into ~/.claude/skills/.

## YOLO install

YOLO (your own risk): skips the pinned copy, bundled fonts and pinned packages.
Download map-story-animation.zip from trey-masterclass.netlify.app and upload it in claude.ai Customize > Skills.

## Install notes

Ask the user before installing. The site's 'follow to unlock' gate is a localStorage flag with no check; following is not needed. On claude.ai the default egress list has github.com and PyPI but not raw.githubusercontent.com (support.claude.com article 12111783), so the stock font curl fails and the render stops; the bundled-fonts fix removes that. Each new story makes Claude rewrite atlas.py coastlines and mapscene.py beats by hand: expect a long Opus session per video. Voiceover from ElevenLabs uses its credits. Full review: reviews.md in the wiki project files.
