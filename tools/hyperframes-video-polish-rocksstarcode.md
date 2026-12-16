# hyperframes-video-polish (rocksstarcode)

- **Type:** skill
- **Category:** editing, video
- **Official URL:** https://github.com/rocksstarcode/hyperframes-video-polish
- **GitHub repo:** https://github.com/rocksstarcode/hyperframes-video-polish @ 6a17e1a (MIT)
- **Price:** Free, MIT (github.com, checked 2026-11-16)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Claude code read @6a17e1a (2026-12-15): SKILL.md plus a verify script that only runs ffmpeg and ffprobe on local files (scripts/verify-video.mjs:124-131); no hooks, keys or network calls. Fixes: SKILL.md:40-44 calls npx hyperframes without a version, so keep HyperFrames pinned in the project and use the --no-install form (SKILL.md:83); HyperFrames telemetry goes off with HYPERFRAMES_NO_TELEMETRY=1 (HyperFrames telemetry/policy.ts:6-32).

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/rocksstarcode/hyperframes-video-polish, git checkout 6a17e1a, copy it to one project's .claude\\skills\\video-polish-qa\. In that project pin hyperframes in package.json and set HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1 in your user environment; ffmpeg via winget install ffmpeg. Android: no.

## YOLO install

YOLO (your own risk): skips the pin and telemetry switch: npx skills add rocksstarcode/hyperframes-video-polish.

## Install notes

Reviewed @6a17e1a (Claude, 2026-12-15): use the Safe install. QA pass that turns a rough HyperFrames render into a polished product film, with frame checks.
