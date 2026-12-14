# explainer-video (manoletre)

- **Type:** skill
- **Category:** generating videos, voice and audio, education
- **Official URL:** https://github.com/manoletre/explainer-video
- **GitHub repo:** https://github.com/manoletre/explainer-video @ cea0674 (MIT; HEAD on 2026-12-05)
- **Price:** Free, MIT (github.com, checked 2026-11-16)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-13

## Safety reason

Claude code read @cea0674 (2026-12-13): no hooks, keys or network calls in the Python scripts; setup scripts pin their packages (setup_voice.sh:20, setup_manim_ce.sh:11) and download voice models, fonts and Blender from their official hosts. Fix: scripts/remotion.py:84 runs npm install without a lockfile, so commit the package-lock.json from the first render. Setup scripts are bash, so on Windows run them in WSL.

## Safe install

Safe install (fixes applied): Claude Code in WSL (Ubuntu): git clone https://github.com/manoletre/explainer-video ~/.claude/skills/explainer-video, git checkout cea0674, then run scripts/setup_voice.sh (and setup_fonts.sh as needed); keep each video's remotion/package-lock.json after the first render so later renders use npm ci. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and lockfile: clone main into ~/.claude/skills/explainer-video and run every setup script.

## Install notes

Reviewed @cea0674 (Claude, 2026-12-13): use the Safe install. Narrated explainer videos (Kokoro voice) with Manim, Motion Canvas, Remotion or Blender scenes.
