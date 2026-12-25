# HibAi-Editing-Studio (HibaBenzahra)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/HibaBenzahra/HibAi-Editing-Studio
- **GitHub repo:** https://github.com/HibaBenzahra/HibAi-Editing-Studio @ 8db1475 (github.com license API reported NOASSERTION; check the repo for a LICENSE before reuse)
- **Price:** Free to use; HibAI Studio License, source-available: no redistribution, resale or modified copies (LICENSE @8db1475, checked 2026-12-24)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-24

## Safety reason

Claude code read @8db1475 (2026-12-24): Python, Node and ffmpeg; dashboard on 127.0.0.1 (00_onboard.py:463); source-available, not open source (LICENSE). Fixes: 00_setup.sh --update (:38) overwrites the skill with the latest release zip; --install runs sudo apt or winget (:147) and pip --break-system-packages (:60), so use a venv and run setup as a check only; 17_gen_scenes.py:31 spends fal.ai credits with FAL_KEY, so leave it unset.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Python 3, Node 18+, ffmpeg, Chrome): git clone https://github.com/HibaBenzahra/HibAi-Editing-Studio, git checkout 8db1475, copy skills\\hibai-studio into one project's .claude\\skills\. In that folder: npm ci --ignore-scripts (locks puppeteer-core 25.15.0). In a Python venv: pip install numpy opencv-python-headless openai-whisper. Run scripts/00_setup.sh with no flag (check only); never --update, --install or --extras. Leave FAL_KEY unset. Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: /plugin marketplace add HibaBenzahra/HibAi-Editing-Studio, then bash scripts/00_setup.sh --install --extras and accept its updates.

## Install notes

Reviewed @8db1475 (Claude, 2026-12-24): use the Safe install. Turns a talking-head video into a reel: pauses cut, word-by-word Darija, Arabic or English captions, brand-colour layouts. Its licence allows personal and client use but no sharing or modified copies.
