# cool-particles and fun-isometric skills (kelvinkn17)

- **Type:** skill
- **Category:** generating videos, design
- **Official URL:** https://skills.klvn.dev
- **GitHub repo:** https://github.com/kelvinkn17/skills @ a8f100a (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-03)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-03

## Safety reason

the wiki code read @a8f100a (2026-12-03): safe with fixes. Risks and fixes: 1) on first export the CLI runs npm i playwright@1.63.0 into ~/.cache/<skill> and downloads Chromium (skills/cool-particles/bin/cp.mjs:23-24,65,79; fun-isometric/bin/fi.mjs:19-20,48,60), older than the 1.65.3 security release this wiki pins; it uses a playwright already in the project's node_modules first (cp.mjs:55-57); fix: install playwright@1.65.3 with --ignore-scripts in the project folder before the first export. 2) The demo site loads Vercel Analytics (cool-particles/main.tsx:4, site/Page.tsx:4; same in fun-isometric); fix: never run the site (vite dev or build), use only SKILL.md, kit/ and bin/. 3) npx skills add and the zip downloads are unpinned; fix: copy the skill folders from a clone at a8f100a.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): git clone https://github.com/kelvinkn17/skills, git -C skills checkout a8f100a, copy skills/cool-particles and skills/fun-isometric into the project's .claude/skills. In that project run npm install --ignore-scripts --save-exact playwright@1.65.3, then npx playwright install chromium, before the first export (needs Bun and ffmpeg). Do not run the vite site. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin, the Playwright 1.65.3 pre-install and the no-site rule.
npx skills add kelvinkn17/skills@cool-particles and npx skills add kelvinkn17/skills@fun-isometric.

## Install notes

Safe, but ask the user before installing.
Claude Code skills; exports need Bun, ffmpeg and Playwright Chromium.
