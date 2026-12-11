# cut-on-the-one

- **Type:** skill
- **Category:** editing, voice and audio
- **Official URL:** https://github.com/fangdididi/cut-on-the-one
- **GitHub repo:** https://github.com/fangdididi/cut-on-the-one @ 77767e1 (MIT; the scout gave only the name; the only repo by that name on GitHub, 2026-10-31)
- **Price:** Free (MIT, github.com, checked 2026-10-31)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-10

## Safety reason

Claude code read @77767e1 (2026-12-10): SKILL.md plus scripts/grid.py, Python standard library only (grid.py:11-17), no network, keys or hooks; it writes only the WAV, plan or report path you pass (grid.py:61,572,655). Fix: the README clone takes the latest commit into the global skills folder, so pin the commit and copy it into one project.

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/fangdididi/cut-on-the-one, git checkout 77767e1, copy the folder to one project's .claude\\skills\\cut-on-the-one\. Python 3 only, nothing to pip install. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit: git clone https://github.com/fangdididi/cut-on-the-one ~/.claude/skills/cut-on-the-one.

## Install notes

Reviewed @77767e1 (Claude, 2026-12-10): use the Safe install. Locks code-rendered video cuts (Remotion, HyperFrames, ffmpeg) to the music's beat grid.
