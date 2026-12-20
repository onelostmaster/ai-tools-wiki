# Kanban Motion (Kanban Studios)

- **Type:** plugin
- **Category:** generating videos
- **Official URL:** https://github.com/4waiz/kanban-motion
- **GitHub repo:** https://github.com/4waiz/kanban-motion @ 443d5db (MIT code; studio marks and example projects excluded)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-25)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-19

## Safety reason

Claude code read @443d5db (2026-12-19): no hooks, keys or telemetry; render.mjs serves the reel on 127.0.0.1 with a path guard (scripts/render.mjs:50-60). Fixes: voiceover.py fetches the 340 MB Kokoro model with no checksum (voiceover.py:44,66), so use --engine system; uv scripts set only lower bounds (voiceover.py:4, align.py:4), so add --exclude-newer; npm install --prefix runs scripts, so use npm ci --ignore-scripts.

## Safe install

Safe install (fixes applied): Claude Code (Windows, Node 18+, Chrome or Edge, ffmpeg, uv): git clone https://github.com/4waiz/kanban-motion, git checkout 443d5db, copy skills\\kanban-motion to one project's .claude\\skills\. Once: npm ci --prefix <skill-dir>\\scripts --ignore-scripts. Run every audio script as uv run --exclude-newer 2026-10-25 <script>.py, and voiceover.py with --engine system (Windows voice, no model download). Do not reuse examples\. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: /plugin marketplace add 4waiz/kanban-motion, npm install --prefix scripts, uv run with the newest packages, and the Kokoro model download.

## Install notes

Reviewed @443d5db (Claude, 2026-12-19): use the Safe install. Motion-graphics launch videos and explainers as code, synced word by word to a voiceover, with music and a mastered mix.
