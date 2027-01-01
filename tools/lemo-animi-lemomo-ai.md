# lemo-animi (lemomo-ai)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/lemomo-ai/lemo-animi
- **GitHub repo:** https://github.com/lemomo-ai/lemo-animi @ bb15d33 (CC BY-NC 4.0)
- **Price:** Free for non-commercial use only, CC BY-NC 4.0 (LICENSE file, checked 2026-11-19); commercial use, including monetised channels, needs a commercial licence from the author (price unknown)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-31

## Safety reason

Claude code read @bb15d33 (2026-12-31): local scripts only; samples are sha256-checked (fetch_instruments.py:61); review server binds 127.0.0.1 (review.py:447). Fixes: SKILL.md:29 runs setup.sh at once and setup.sh:104 installs unpinned packages, so make the venv yourself first; sound.py:339 sends narration text to Microsoft Edge TTS, so keep it non-private; gen.sh:50 sends image prompts to OpenAI via Codex CLI.

## Safe install

Safe install (fixes applied): Claude Code on your PC (ffmpeg, zsh, about 1.7 GB): git clone https://github.com/lemomo-ai/lemo-animi, git checkout bb15d33. Before the skill runs setup, make its venv: uv venv -p 3.12 ~/lemo-animi-env/venv, then uv pip install --python ~/lemo-animi-env/venv/bin/python --exclude-newer 2026-11-18 pillow numpy opencv-python-headless onnxruntime scipy soundfile soxr edge-tts. Then sh plugin/skills/lemo-animi/scripts/setup.sh instruments (checksummed). Skip setup.sh model. Images need the Codex CLI: npm install --ignore-scripts @openai/codex@0.170.0 in a folder on PATH, then codex login. Put no private text in narration. Non-commercial use only.

## YOLO install

YOLO (your own risk): skips the fixes: let the skill run sh setup.sh itself (latest packages, optional model by size check only), npm i -g @openai/codex, any narration text.

## Install notes

Reviewed @bb15d33 (Claude, 2026-12-31): use the Safe install. Makes stop-motion shorts from one line: image-model puppets moved frame by frame in code, eight material styles, score from sampled instruments, Edge TTS narration. Also runs in Codex, which uses its built-in image tool. CC BY-NC 4.0: non-commercial only.
