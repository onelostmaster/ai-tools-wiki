# manimate (bassimeledath)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/bassimeledath/manimate
- **GitHub repo:** https://github.com/bassimeledath/manimate @ 9cb280b (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-13)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-20

## Safety reason

Claude code read @9cb280b (2026-12-20): a Manim skill whose scripts only call manim, python3 and ffmpeg (scripts/render.sh); no network, keys or telemetry. Fixes: the npm route runs a postinstall (package.json:20, bin/postinstall.js:7) that symlinks the package into ~/.claude, ~/.codex and ~/.agents skills (bin/install.sh:11-35), so clone into one project instead; SKILL.md:78 says pip install manim with no version, so pin manim 0.22.1.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Python 3.10+, ffmpeg): git clone https://github.com/bassimeledath/manimate, git checkout 9cb280b, copy it to one project's .claude\\skills\\manimate\\ (not the npm or npx route). In a venv: pip install manim==0.22.1. LaTeX is optional. Android: no.

## YOLO install

YOLO (your own risk): skips the pins: npx @bassimeledath/manimate (its postinstall links the skill into every agent folder) and pip install manim.

## Install notes

Reviewed @9cb280b (Claude, 2026-12-20): use the Safe install. Turns a plain-language request into a Manim explainer animation (MP4, or GIF on request).
