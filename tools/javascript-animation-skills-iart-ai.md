# javascript-animation-skills (iart-ai)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/iart-ai/javascript-animation-skills
- **GitHub repo:** https://github.com/iart-ai/javascript-animation-skills @ 096fc18 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-17

## Safety reason

Claude code read @096fc18 (2026-12-17): two skills and 4 Node scripts; no hooks, telemetry, keys or network calls of their own (the plugin ships only plugin.json). render.mjs opens your local HTML in headless Chrome via playwright-core and pipes frames to ffmpeg (scripts/render.mjs:41-88). Fixes: SKILL.md:91 says npm i playwright-core with no version, so pin 1.66.0; the README installs with npx skills add (latest), so clone the pinned commit.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 18+, ffmpeg, Chrome): git clone https://github.com/iart-ai/javascript-animation-skills, git checkout 096fc18, copy skills\\javascript-animation and skills\\soundtrack into one project's .claude\\skills\. In that project: npm install --save-exact playwright-core@1.66.0. Render only pages you made. Android: no.

## YOLO install

YOLO (your own risk): skips the pins: npx skills add iart-ai/javascript-animation-skills (or /plugin marketplace add), then npm i playwright-core.

## Install notes

Reviewed @096fc18 (Claude, 2026-12-17): use the Safe install. Short canvas animations drawn in code with a Web Audio score, rendered to MP4.
