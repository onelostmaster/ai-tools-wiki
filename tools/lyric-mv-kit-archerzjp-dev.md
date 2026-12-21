# lyric-mv-kit (archerzjp-dev)

- **Type:** skill
- **Category:** generating videos, voice and audio
- **Official URL:** https://github.com/archerzjp-dev/lyric-mv-kit
- **GitHub repo:** https://github.com/archerzjp-dev/lyric-mv-kit @ 18f5e6e (MIT code; docs under LICENSE-docs.md)
- **Price:** Free on GitHub, MIT for code (LICENSE file, checked 2026-11-21); Suno songs for commercial use need a paid Suno plan per the README (check suno.com)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-20

## Safety reason

Claude code read @18f5e6e (2026-12-20): a director skill plus a HyperFrames starter; install.sh only copies into its own skill folder (install.sh:7-16). Fixes: render.md:12-15 runs npx hyperframes with no version, so pin 0.10.58; HyperFrames telemetry goes off with HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1 (HyperFrames telemetry/policy.ts:6-32); starter/index.html:7 loads gsap 3.15.0 from jsDelivr, so serve a local copy.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 20+, Chrome, ffmpeg): git clone https://github.com/archerzjp-dev/lyric-mv-kit, git checkout 18f5e6e, copy skill\\lyric-mv-director and starter\\ into one project (skip install.sh). In that project: npm install --save-exact hyperframes@0.10.58 gsap@3.15.0, point the gsap script tag in index.html at node_modules\\gsap\\dist\\gsap.min.js, run npx --no-install hyperframes, and set HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1 in your user environment. Android: no.

## YOLO install

YOLO (your own risk): skips the pins and the telemetry switch: bash install.sh, then npx hyperframes (latest) with gsap from the CDN.

## Install notes

Reviewed @18f5e6e (Claude, 2026-12-20): use the Safe install. Turns a song (WAV) and its lyrics into a lyric music video with HyperFrames.
