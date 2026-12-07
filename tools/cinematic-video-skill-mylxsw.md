# cinematic-video-skill (mylxsw)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/mylxsw/cinematic-video-skill
- **GitHub repo:** https://github.com/mylxsw/cinematic-video-skill @ 0fbcccc (MIT)
- **Price:** Free on GitHub, MIT; Remotion needs a company license above small-team size (README, checked 2026-12-01)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @0fbcccc (2026-12-06): instructions plus a Remotion template, no hooks or keys. Fixes: template/video/package.json:9-17 uses ^ ranges with no lockfile, so remove the ^ before npm i; template/tools/setup.sh:10-12 downloads three Google Fonts files from github.com/google/fonts (expected). setup.sh is bash, so on Windows run it in WSL or Git Bash.

## Safe install

Safe install (fixes applied): Windows: git clone https://github.com/mylxsw/cinematic-video-skill, git checkout 0fbcccc, copy the folder to one project's .claude\\skills\\cinematic-video\\ (README). In each new project, delete every ^ in template/video/package.json (exact 4.0.529 Remotion versions) before setup.sh runs npm i; run setup.sh in WSL or Git Bash. Remotion is free for individuals and small teams. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and exact versions: copy main into .claude/skills and let setup.sh run npm i with the ^ ranges.

## Install notes

Reviewed @0fbcccc (Claude, 2026-12-06): use the Safe install. Research-to-film skill for timeline-style explainer videos in Remotion.
