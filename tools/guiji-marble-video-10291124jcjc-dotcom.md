# guiji-marble-video (10291124jcjc-dotcom)

- **Type:** skill
- **Category:** generating videos, 3D and games
- **Official URL:** https://github.com/10291124jcjc-dotcom/guiji-marble-video
- **GitHub repo:** https://github.com/10291124jcjc-dotcom/guiji-marble-video @ 8836400 (no licence file)
- **Price:** Free on GitHub, no license listed (github.com, checked 2026-11-18)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-17

## Safety reason

Claude code read @8836400 (2026-12-17): render.py cuts the audio with ffmpeg, finds onsets with librosa, then runs Blender --background --factory-startup on build_scene.py (scripts/render.py:62-93); no network, keys or telemetry, and it refuses to overwrite output (render.py:55-56). Fixes: requirements.txt pins only librosa 1.0.1, so bound its dependencies by date. No LICENSE file and the sample uses a DJ Kartier track: keep output personal.

## Safe install

Safe install (fixes applied): Claude Code (Windows; Python 3.12, Blender 5.2, FFmpeg): git clone https://github.com/10291124jcjc-dotcom/guiji-marble-video, git checkout 8836400, copy it to one project's .claude\\skills\\guiji-marble-video\. In a venv: uv pip install --exclude-newer 2026-11-17 -r requirements.txt. Use your own music; no licence file, so keep the videos personal. Android: no.

## YOLO install

YOLO (your own risk): skips the date bound: python -m pip install -r requirements.txt into your main Python.

## Install notes

Reviewed @8836400 (Claude, 2026-12-17): use the Safe install. Turns up to 20 s of music into a 9:16 Blender marble-run video that hits on the beat.
