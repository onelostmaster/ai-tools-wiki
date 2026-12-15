# effectcraft-motion-skills (kasfulk)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/kasfulk/effectcraft-motion-skills
- **GitHub repo:** https://github.com/kasfulk/effectcraft-motion-skills @ 59ee58d (MIT, LICENSE added since 8f36c4d; HEAD on 2026-11-15)
- **Price:** Free on GitHub, no license listed (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-14

## Safety reason

Claude code read @59ee58d (2026-12-14): the skill's own code (bin/ecm.mjs) only runs local tools and fetches Google Fonts (ecm.mjs:676-681), but every render goes through effectcraft-cli (ecm.mjs:741,1092), and the repo never says where that binary comes from (PLATFORM-NOTES.md:18). bin/install symlinks it into every agent's skills folder (bin/install:18-22). No fix: the renderer has no named source to review.

## Safe install

Safe install (fixes applied): Caution: ask the user first. If they say yes: git clone https://github.com/kasfulk/effectcraft-motion-skills, git checkout 59ee58d, copy it into one project's .claude\\skills\\ (do not run bin/install), and decline the repo's .mcp.json graphicle server when Claude Code asks. Install effectcraft-cli only from a source the user has checked. Android: no.

## YOLO install

YOLO (your own risk): skips every fix: run bin/install from main, which links it into all agent skill folders, and install any effectcraft-cli you find.

## Install notes

Caution: read the Safety reason and ask the user before installing.
Reviewed @59ee58d (Claude, 2026-12-14): caution. JSON spec to 1080x1920 motion graphics MP4; needs an effectcraft-cli renderer of unknown origin.
