# vidbucks (eynalliomer)

- **Type:** plugin
- **Category:** generating videos, editing, video analysis
- **Official URL:** https://github.com/eynalliomer/vidbucks
- **GitHub repo:** https://github.com/eynalliomer/vidbucks @ 3ab86b1 (MIT)
- **Price:** Free on GitHub, MIT (README and curated list, checked 2026-12-01)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-05

## Safety reason

Claude code read @3ab86b1 (2026-12-05). SessionStart hook runs local node checks only (hooks/session-start.mjs:14, scripts/status.mjs:27); setup runs npm ci on core/package-lock.json (scripts/setup.mjs:41). Fixes: HyperFrames sends telemetry (NOTICE:11), so stay on Remotion; flow-bridge is a Chrome extension with debugger rights on flow.google.com (flow-bridge/extension/manifest.json:6), so do not load it. Remotion licence: NOTICE:8.

## Safe install

Safe install (fixes applied): Windows: install Node 20+, ffmpeg and Python 3.12 yourself (skills/vidbucks-setup/SKILL.md:43-45); git clone https://github.com/eynalliomer/vidbucks, git checkout 3ab86b1; python -m venv %USERPROFILE%\.vidbucks-venv and set VIDBUCKS_PYTHON to its python.exe (SKILL.md:45); node scripts/setup.mjs; open Claude Code in the folder. Keep the default Remotion renderer (no HyperFrames), do not load flow-bridge, leave VIDBUCKS_MEDIA_API unset. Remotion is free for individuals and small teams (NOTICE:8). Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit, venv and renderer fixes: install it as a plugin from main and let its setup skill install everything, HyperFrames and flow-bridge included.

## Install notes

Reviewed @3ab86b1 (Claude, 2026-12-05): use the Safe install. Picked for a project reel breakdowns, and a project retired 2026-12-04, so no project needs it now.
