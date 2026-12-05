# cool-particles and fun-isometric skills (kelvinkn17)

- **Type:** skill
- **Category:** generating videos, design
- **Official URL:** https://skills.klvn.dev
- **GitHub repo:** https://github.com/kelvinkn17/skills @ a8f100a (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-03)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-04

## Safety reason

the wiki code read @a8f100a (2026-12-03): safe with fixes. First export runs npm i playwright@1.63.0 and downloads Chromium (cool-particles/bin/cp.mjs:23,65,79; fun-isometric/bin/fi.mjs:19,48,60), older than the 1.65.3 security pin, but a project copy wins (cp.mjs:55-57); fix: pre-install 1.65.3. The demo site loads Vercel Analytics (main.tsx:4); fix: never run it. Installs are unpinned; fix: copy at a8f100a.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): git clone https://github.com/kelvinkn17/skills, git -C skills checkout a8f100a, copy skills/cool-particles and skills/fun-isometric into the project's .claude/skills. In that project run npm install --ignore-scripts --save-exact playwright@1.65.3, then npx playwright install chromium, before the first export (needs Bun and ffmpeg). Do not run the vite site. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the pin, the Playwright 1.65.3 pre-install and the no-site rule.
npx skills add kelvinkn17/skills@cool-particles and npx skills add kelvinkn17/skills@fun-isometric.

## Install notes

Safe, but ask the user before installing.
Claude Code skills; exports need Bun, ffmpeg and Playwright Chromium.
