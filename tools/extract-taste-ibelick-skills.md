# extract-taste (ibelick/skills)

- **Type:** skill
- **Category:** design, building a site
- **Official URL:** https://ibelick.com/skills
- **GitHub repo:** [https://github.com/ibelick/skills](https://github.com/ibelick/skills) @ aa3806d (MIT; skill folder skills/extract-taste)
- **Price:** Free (MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude code read skills/extract-taste @aa3806d (2026-12-09): no hooks or keys; measure.mjs runs your installed Chrome headless with a throwaway profile, extensions off, deleted after each run (measure.mjs:46-47,97), and writes only to the output folder you name. canvas.js saves layout in browser localStorage only (canvas.js:160,340). Fix: npx skills add takes the latest commit, so copy the folder at the pin.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 18+ and Chrome): git clone https://github.com/ibelick/skills, git checkout aa3806d, copy only skills/extract-taste to one project's .claude\\skills\. Point it at sites and images you choose; it opens them in headless Chrome. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and installs all 14 skills: npx skills add ibelick/skills.

## Install notes

Reviewed @aa3806d (Claude, 2026-12-09): use the Safe install. Turns a site, image or video into a measured style canvas (palette, fonts, type scale, components) to build from.
