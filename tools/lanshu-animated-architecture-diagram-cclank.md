# lanshu-animated-architecture-diagram (cclank)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/cclank/lanshu-animated-architecture-diagram
- **GitHub repo:** https://github.com/cclank/lanshu-animated-architecture-diagram @ c17f5b4 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-12)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Claude code read @c17f5b4 (2026-12-15): one Python script using Pillow only (scripts/render_animated_diagram.py:9); no network calls, keys or hooks; it writes PNG, GIF and Excalidraw JSON into the --outdir you pass (render_animated_diagram.py:280,659-662,755). Fix: requirements.txt has Pillow>=10.0.0 with no upper bound, so pin it.

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/cclank/lanshu-animated-architecture-diagram, git checkout c17f5b4, uv venv .venv, uv pip install -p .venv pillow==13.0.0; copy the folder to one project's .claude\\skills\. Android: no.

## YOLO install

YOLO (your own risk): skips the pins: clone main and python3 -m pip install -r requirements.txt into your system Python.

## Install notes

Reviewed @c17f5b4 (Claude, 2026-12-15): use the Safe install. Animated architecture diagrams (GIF, PNG, Excalidraw JSON) from a JSON spec.
