# chatgpt-gif-cinema (antropos17)

- **Type:** skill
- **Category:** generating videos, editing
- **Official URL:** https://github.com/antropos17/chatgpt-gif-cinema
- **GitHub repo:** https://github.com/antropos17/chatgpt-gif-cinema @ e5f8968 (source-available evaluation licence, LICENSE file)
- **Price:** Free for personal, non-commercial evaluation only (GIF Cinema Source-Available Evaluation License v1.0, LICENSE:1-5, checked 2026-12-08); OpenAI image API billed per use
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-08

## Safety reason

Claude code read @e5f8968 (2026-12-08): no hooks; the only network call is OpenAI image generation (gif_cinema/cli.py:20,291) using OPENAI_API_KEY from your environment (cli.py:356-358); ffmpeg runs with timeouts and no stdin (cli.py:233-236). Licence is evaluation-only, non-commercial (LICENSE:1-5). Fix: use a spend-capped OpenAI project key, set in your shell.

## Safe install

Safe install (fixes applied): Windows: git clone https://github.com/antropos17/chatgpt-gif-cinema, git checkout e5f8968, python -m venv .venv, .\.venv\\Scripts\\Activate.ps1, python -m pip install . (Pillow only, pyproject.toml:11); copy .agents/skills/gif-cinema to one project's .claude\\skills\. Set OPENAI_API_KEY to a spend-capped project key in your shell, never in chat. Personal, non-commercial evaluation only. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and key cap: download the skill 0.4.3 release ZIP and use your main OpenAI key.

## Install notes

Reviewed @e5f8968 (Claude, 2026-12-08): use the Safe install. Short animated films stitched from OpenAI-generated GIF shots; evaluation licence only.
