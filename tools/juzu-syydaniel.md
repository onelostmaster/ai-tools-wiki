# juzu (syydaniel)

- **Type:** skill
- **Category:** generating videos, editing
- **Official URL:** https://github.com/syydaniel/juzu
- **GitHub repo:** https://github.com/syydaniel/juzu @ 92b8cee (MIT)
- **Price:** Free on GitHub, MIT (LICENSE file, checked 2026-11-20)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-16

## Safety reason

Claude code read @92b8cee (2026-12-16): macOS-only Bilibili explainer pipeline (MLX voice clone and Whisper, scripts/tts.py:161-180); no telemetry, keys or uploads (publish.py:2). Fixes: juzu new runs npm install in set/ (new.py:41-43), so pass --no-npm and use npm ci --ignore-scripts; requirements.txt leaves numpy and torch unpinned, so bound the date; the scorer fetches the ct-punc model from Hugging Face on first use (scorer.py:93-97).

## Safe install

Safe install (fixes applied): Claude Code on macOS (Apple Silicon) only; Windows and Android: no (MLX models). git clone https://github.com/syydaniel/juzu ~/.claude/skills/juzu, git checkout 92b8cee, copy config.example.json to config.json. In a venv: uv pip install --exclude-newer 2026-11-22 -r scripts/copy/requirements.txt. Start each episode with juzu new <name> --no-npm, then npm ci --ignore-scripts in set/. Keep Claude Code's permission prompts on.

## YOLO install

YOLO (your own risk): skips --no-npm and the date bound: juzu new runs npm install, and pip install -r scripts/copy/requirements.txt takes the newest numpy and torch.

## Install notes

Reviewed @92b8cee (Claude, 2026-12-16): use the Safe install. macOS only (MLX voice clone and Whisper, DaVinci Resolve), so it does not run on the Windows PC.
