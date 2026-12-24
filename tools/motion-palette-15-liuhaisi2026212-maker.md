# motion-palette-15 (liuhaisi2026212-maker)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/liuhaisi2026212-maker/motion-palette-15
- **GitHub repo:** https://github.com/liuhaisi2026212-maker/motion-palette-15 @ 681838e (MIT (LICENSE file; github.com license API reported NOASSERTION))
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-05)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-23

## Safety reason

Claude code read @681838e (2026-12-23): Canvas and Three.js films in the browser, a preview server on 127.0.0.1 (server.mjs:10), ffmpeg for export; no telemetry or keys. Fixes: README.md:18 runs npx -y skills add -g --all from latest main, so clone at 681838e; puppeteer-core is ^23.0.0, so pin it; tools/remotion.mjs:19-34 clones video-shotcraft (atomgit.com fallback) and runs npm ci, so skip remotion.mjs setup.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 18+, ffmpeg, Chrome): git clone https://github.com/liuhaisi2026212-maker/motion-palette-15, git checkout 681838e, copy skills\\shiwu-huajing into one project's .claude\\skills\. In its starter folder: npm install --ignore-scripts --save-exact puppeteer-core@23.11.1 (only for command-line renders). Don't run node tools/remotion.mjs setup. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: npx -y skills add liuhaisi2026212-maker/motion-palette-15 -g --all, plus remotion.mjs setup.

## Install notes

Reviewed @681838e (Claude, 2026-12-23): use the Safe install. Chinese-language motion-graphics skill: 15 visual styles with Canvas and Three.js recipes that export MP4 with music.
