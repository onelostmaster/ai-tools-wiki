# motion-reel (10291124jcjc-dotcom)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/10291124jcjc-dotcom/motion-reel
- **GitHub repo:** https://github.com/10291124jcjc-dotcom/motion-reel @ be8912b (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-20

## Safety reason

Claude code read @be8912b (2026-12-20): renders a local HTML reel with Playwright and pipes frames to ffmpeg (scripts/render.py:30-33,111); the other scripts call only ffmpeg, numpy, scipy and PIL; no network, keys or telemetry. Fixes: SKILL.md:21 and README.md:50 install playwright, numpy, scipy and pillow with no versions, so add a date bound; README.md:40 clones into the global skills folder, so put it in one project.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Python 3.10+, ffmpeg, Chrome or Edge): git clone https://github.com/10291124jcjc-dotcom/motion-reel, git checkout be8912b, copy it to one project's .claude\\skills\\motion-reel\. In a venv: uv pip install --exclude-newer 2026-10-01 playwright numpy scipy pillow. Render only reels you made. Android: no.

## YOLO install

YOLO (your own risk): skips the date bound and the project folder: git clone into ~/.claude/skills and pip install playwright numpy scipy pillow.

## Install notes

Reviewed @be8912b (Claude, 2026-12-20): use the Safe install. Builds short motion-design promo reels in HTML with synthesized audio and renders them to MP4.
