# blender-anything (phone video to Blender room)

- **Type:** skill
- **Category:** 3D and games, creative tools
- **Official URL:** https://github.com/TiElixir/blender-anything
- **GitHub repo:** https://github.com/TiElixir/blender-anything @ 60cdfb2 (main, 2026-12-21; MIT)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @60cdfb2: safe with fixes. Scripts run only ffmpeg, ffprobe and RealityScan locally (skills/blender-anything/scripts/frames.py:20-23; realityscan.py:38); no network code found. Python deps are open ranges (requirements.txt:1-3); fix: pin numpy==2.5.5 scipy==1.18.1 pillow==13.0.0 in a venv.

## Safe install

Safe install (fixes applied):
Needs Blender 5, ffmpeg, Python 3.10+. git clone https://github.com/TiElixir/blender-anything && git -C blender-anything checkout 60cdfb2c06721f9337d07c6858c905025b939738
python -m venv ba-venv, then ba-venv pip install numpy==2.5.5 scipy==1.18.1 pillow==13.0.0
Copy skills/blender-anything into ~/.claude/skills/ for one test project.

## YOLO install

YOLO (your own risk): skips the commit pin and the dependency pins.
/plugin marketplace add TiElixir/blender-anything

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
