# Molecular_Animation (AmadeusBio-ai)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/AmadeusBio-ai/Molecular_Animation
- **GitHub repo:** https://github.com/AmadeusBio-ai/Molecular_Animation @ 14bf9e4 (Apache-2.0)
- **Price:** Free on GitHub, Apache-2.0 (github.com, checked 2026-11-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-26

## Safety reason

Claude code read @14bf9e4 (2026-12-26): Python shot scripts for Blender 5.2; pipeline.py:182 downloads structures from RCSB and :537 its own release zips, with path checks (:542); no telemetry or keys. Fixes: requirements.txt:3-4 takes numpy>= and Pillow>=, so bound them by date; the optional Blender MCP turns on Blender's online access (docs/setup.md:68) and runs any Python, so render headless with pipeline.py instead.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Blender 5.2 LTS, ffmpeg, a Cycles GPU): git clone https://github.com/AmadeusBio-ai/Molecular_Animation, git checkout 14bf9e4, open Claude Code in that folder (its /new-film skill is in .claude\\skills\). In a venv: uv pip install --exclude-newer 2026-10-24 -r requirements.txt. Render headless with python pipeline.py build and still; skip the Blender MCP setup. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: pip install -r requirements.txt, plus the Blender MCP add-on and server from docs/setup.md with Allow Online Access on.

## Install notes

Reviewed @14bf9e4 (Claude, 2026-12-26): use the Safe install. Turns a brief and PDB or AlphaFold structures into labelled molecular animation films in Blender.
