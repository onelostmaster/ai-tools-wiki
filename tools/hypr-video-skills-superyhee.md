# hypr-video-skills (superyhee)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/superyhee/hypr-video-skills
- **GitHub repo:** https://github.com/superyhee/hypr-video-skills @ 69b8860 (MIT in package.json; no LICENSE file)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-05)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-18

## Safety reason

Claude code read @69b8860 (2026-12-18): a skill plus a prebuilt 700 KB bundle (source not in this repo); grep finds no network calls, only ffmpeg via spawn (dist/render-video.mjs:6543,6630). Fixes: .claude/settings.json:2-16 points Claude Code at a Bedrock proxy on 127.0.0.1:8888 with auth skipped and turns on ralph-loop, so copy only skill/ and never open Claude Code in the clone; SKILL.md:20 runs npx hypr-video-cli (latest), so pin 0.4.1.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 20+, FFmpeg): git clone https://github.com/superyhee/hypr-video-skills, git checkout 69b8860, copy only the skill\\ folder to one project's .claude\\skills\\hypr-video\\ (never start Claude Code inside the clone: its .claude\\settings.json reroutes the API). In that project: npm install --save-exact hypr-video-cli@0.4.1, and run it as npx --no-install hypr-video-cli. Android: no.

## YOLO install

YOLO (your own risk): skips the pin and the folder rule: npx hypr-video-cli (latest) as SKILL.md says, from anywhere.

## Install notes

Reviewed @69b8860 (Claude, 2026-12-18): use the Safe install. Renders MP4 from a JSON scene file with animations, captions and effects.
