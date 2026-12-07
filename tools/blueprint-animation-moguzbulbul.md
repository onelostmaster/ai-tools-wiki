# blueprint-animation (moguzbulbul)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/moguzbulbul/blueprint-animation
- **GitHub repo:** https://github.com/moguzbulbul/blueprint-animation @ 29aa30b (CC BY-NC 4.0, LICENSE file)
- **Price:** Free for non-commercial use, CC BY-NC 4.0 (LICENSE file and README.md:61-64, checked 2026-12-05); commercial use needs the author's written permission
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @29aa30b (2026-12-05): instructions only (SKILL.md, a 474-line example-scene.jsx, LICENSE, media); no scripts, hooks, network calls or keys. Licence is CC BY-NC 4.0, non-commercial only (LICENSE:1, README.md:61-64). The release ZIP (README.md:49) is a separate build, not the reviewed commit; fix: build the ZIP from the commit (README.md:55-59).

## Safe install

Safe install (fixes applied): claude.ai: git clone https://github.com/moguzbulbul/blueprint-animation, git checkout 29aa30b, zip a blueprint-animation folder holding SKILL.md and example-scene.jsx only (README.md:55-59, media left out), then Customize > Skills > Upload a skill. Claude Code (Windows): copy the same two files to %USERPROFILE%\.claude\\skills\\blueprint-animation\. Non-commercial use only (CC BY-NC 4.0).

## YOLO install

YOLO (your own risk): skips the pinned commit and your own build: download blueprint-animation.zip v1.3.1 from the repo's Releases (README.md:49) and upload it in Customize > Skills.

## Install notes

Reviewed @29aa30b (Claude, 2026-12-05): use the Safe install. Animates before/after UX screens from Figma in Claude Design; not a video-channel tool. Non-commercial licence.
