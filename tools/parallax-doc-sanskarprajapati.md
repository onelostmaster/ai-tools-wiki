# parallax-doc (sanskarprajapati)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/sanskarprajapati/parallax-doc
- **GitHub repo:** https://github.com/sanskarprajapati/parallax-doc @ 6580f0a (licence not stated (github.com reports NOASSERTION))
- **Price:** Free on GitHub, MIT (LICENSE @6580f0a, checked 2026-12-29)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-29

## Safety reason

Claude code read @6580f0a (2026-12-29): HyperFrames HTML compositions, Python plate tools, GSAP pinned at 3.14.2 from jsDelivr (film/index.html:14); no hooks, MCP or telemetry. Fixes: render.sh:5, new_film.sh and check_setup.sh run npx --yes hyperframes (latest), so pin 0.10.58 with telemetry off; gen_plates.py:21 sends prompts to paid OpenRouter, so set OPENROUTER_API_KEY only to use it; requirements.txt has >= ranges, so bound by date.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 18+, ffmpeg, Python 3.9+): git clone https://github.com/sanskarprajapati/parallax-doc, git checkout 6580f0a, copy plugin\\skills\\parallax-doc into one project's .claude\\skills\. In its scripts folder replace npx --yes hyperframes with npx --yes hyperframes@0.10.58 in the three .sh files, and set HYPERFRAMES_NO_TELEMETRY=1 and DO_NOT_TRACK=1. In a venv: uv pip install --exclude-newer 2026-11-01 -r requirements.txt. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: /plugin marketplace add sanskarprajapati/parallax-doc, then the scripts as shipped (npx --yes hyperframes, latest).

## Install notes

Reviewed @6580f0a (Claude, 2026-12-29): use the Safe install. Makes short cinematic history documentaries with one continuous 2.5D camera over layered archival or AI image plates.
