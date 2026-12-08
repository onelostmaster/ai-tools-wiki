# claude-remotion-skill (cmak34)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/cmak34/claude-remotion-skill
- **GitHub repo:** https://github.com/cmak34/claude-remotion-skill @ bfcbaee (MIT)
- **Price:** Free on GitHub, MIT (LICENSE file, checked 2026-11-20); Remotion has its own licence (free for individuals and small teams)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-07

## Safety reason

Claude code read @bfcbaee (2026-12-07): one skill, a Remotion template and 3 bash helpers; no hooks, keys or network calls of its own. scripts/cleanup.sh deletes only video_*.mp4 in ./output and has --dry-run. Fix: template/package.json:9-12 uses ^ ranges with no lockfile, so pin exact versions before npm install. scaffold.sh refuses a non-empty folder unless --force (lines 36-39).

## Safe install

Safe install (fixes applied): Claude Code (Windows, Git Bash or WSL for the .sh helpers): git clone https://github.com/cmak34/claude-remotion-skill, git checkout bfcbaee, copy the folder to %USERPROFILE%\.claude\\skills\\claude-remotion-skill\. In each scaffolded project, replace the ^ ranges in package.json with exact versions (e.g. remotion and @remotion/cli 4.0.539) before npm install; run cleanup.sh with --dry-run first. Remotion is free for individuals and small teams. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and exact versions: copy main into your skills folder and npm install the template as shipped.

## Install notes

Reviewed @bfcbaee (Claude, 2026-12-07): use the Safe install. Manifest-driven Remotion template for product and screen-recording videos.
