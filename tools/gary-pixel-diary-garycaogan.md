# gary-pixel-diary (garycaogan)

- **Type:** skill
- **Category:** generating videos, 3D and games
- **Official URL:** https://github.com/garycaogan/gary-pixel-diary
- **GitHub repo:** https://github.com/garycaogan/gary-pixel-diary @ 4bead4a (MIT; tag v1.0.1, HEAD on 2026-11-29)
- **Price:** Free, MIT (github.com, checked 2026-11-16)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-12

## Safety reason

Claude code read @4bead4a (2026-12-12): Python with numpy, Pillow and fontTools (pyproject.toml:6); no network calls, keys, hooks. It renders through npx hyperframes@0.8.181, pinned (pixel_diary/build.py:22,267), then ffmpeg. Fixes: dependencies are lower-bound only, so install with a date bound; HyperFrames telemetry goes off with HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1 (HyperFrames packages/cli/src/telemetry/policy.ts:6-32).

## Safe install

Safe install (fixes applied): Windows: git clone --branch v1.0.1 --depth 1 https://github.com/garycaogan/gary-pixel-diary, then uv venv .venv and uv pip install -p .venv --exclude-newer 2026-12-12 -e . ; set HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1 in your user environment; Node 20+ and ffmpeg for rendering. Copy skill\\pixel-diary to one project's .claude\\skills\. Android: no.

## YOLO install

YOLO (your own risk): skips the date bound and telemetry switch: pip install -e . from main and render with HyperFrames defaults.

## Install notes

Reviewed @4bead4a (Claude, 2026-12-12): use the Safe install. Pixel visual-novel diary videos from an episode JSON, rendered with HyperFrames.
