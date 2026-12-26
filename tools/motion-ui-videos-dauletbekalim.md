# motion-ui-videos (dauletbekalim)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/dauletbekalim/motion-ui-videos
- **GitHub repo:** https://github.com/dauletbekalim/motion-ui-videos @ 1fca65f (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-04)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-25

## Safety reason

Claude code read @1fca65f (2026-12-25): a Remotion 4.0.529 template (exact pins plus package-lock.json) with a sound engine in plain Node; no hooks, MCP, telemetry or keys. Fixes: /plugin marketplace add follows latest main (README.md:17), so clone at 1fca65f; SKILL.md:104 says npm install, so use npm ci --ignore-scripts from the lockfile; fonts.ts:10-11 fetches Inter and JetBrains Mono from Google Fonts at render, so expect that call.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 18.12+): git clone https://github.com/dauletbekalim/motion-ui-videos, git checkout 1fca65f, copy skills\\motion-ui-videos into one project's .claude\\skills\. In each new video folder: npm ci --ignore-scripts (uses its package-lock.json), then the first render downloads Remotion's headless Chrome. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: /plugin marketplace add dauletbekalim/motion-ui-videos, then /plugin install motion-ui-videos@motion-ui-videos and npm install.

## Install notes

Reviewed @1fca65f (Claude, 2026-12-25): use the Safe install. Makes product reels, launch films, UI loops and App Store previews in Remotion from an app's own repo, with sound designed in code.
