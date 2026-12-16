# Archify (diagram and explainer skill)

- **Type:** skill
- **Category:** documentation, design
- **Official URL:** https://github.com/tt-a1i/archify
- **GitHub repo:** https://github.com/tt-a1i/archify @ 694919b (main, 2026-12-16; Apache-2.0; v3.3.4)
- **Price:** Free (Apache-2.0, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @694919b (archify/ folder): safe with fixes. No CDN, analytics or beacon in archify/; the code-analysis server posts only to its own local routes with a token (modules/code-analysis/bin/serve.mjs:431-465); PR analysis calls api.github.com (lib/pull-request.mjs:36). A prebuilt archify.zip sits at the repo root; fix: zip archify/ yourself at the pinned commit.

## Safe install

Safe install (fixes applied):
git clone --depth 1 https://github.com/tt-a1i/archify && git -C archify fetch --depth 1 origin 694919b8b402137380e97b4f65f0f9ae244cf622 && git -C archify checkout 694919b8b402137380e97b4f65f0f9ae244cf622
Claude Code: copy archify/archify to ~/.claude/skills/archify (needs Node).
claude.ai: zip the archify/archify folder yourself (folder as zip root) and upload it under Customize > Skills; skip the committed archify.zip.
To stop page offers, add [archify explainer: on-demand] to CLAUDE.md (SKILL.md description).

## YOLO install

YOLO (your own risk): skips the commit pin and uses the committed zip.
Upload archify.zip from the repo root under Customize > Skills.

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
