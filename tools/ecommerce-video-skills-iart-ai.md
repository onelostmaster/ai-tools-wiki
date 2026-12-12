# ecommerce-video-skills (iart-ai)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/iart-ai/ecommerce-video-skills
- **GitHub repo:** https://github.com/iart-ai/ecommerce-video-skills @ 18bdc66 (MIT; HEAD on 2026-12-08)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-11

## Safety reason

Claude code read @18bdc66 (2026-12-11): 3 markdown skills and 3 short ffmpeg/ffprobe scripts; no hooks, MCP servers, keys or network calls (.claude-plugin/plugin.json). Fixes: scripts/seek-shot.sh:18 runs npx -y playwright unpinned, so pin playwright@1.66.0; the slideshow references install packages unpinned (timing-and-audio.md:20, templating-folder.md:13), so install them with a date bound.

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/iart-ai/ecommerce-video-skills, git checkout 18bdc66, copy the folders under skills\\ to one project's .claude\\skills\. In seek-shot.sh use npx -y playwright@1.66.0. For the slideshow beat sync: uv pip install --exclude-newer 2026-12-11 librosa soundfile; for folder templating: npm install --save-exact sharp@0.35.6 exifr@7.1.3. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and package pins: /plugin marketplace add iart-ai/ecommerce-video-skills, then /plugin install ecommerce-video-skills.

## Install notes

Reviewed @18bdc66 (Claude, 2026-12-11): use the Safe install. Product demo, sale promo and photo slideshow videos built in an existing Remotion project.
