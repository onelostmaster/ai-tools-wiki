# antialgorithm (creative default-breaker)

- **Type:** skill
- **Category:** creative tools, design, writing
- **Official URL:** https://github.com/mankidev/antialgorithm
- **GitHub repo:** https://github.com/mankidev/antialgorithm @ 8e00a8e (main, 2026-12-13; MIT; v1.1.0 in plugin.json)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @8e00a8e: safe with fixes. Markdown plus 5 local Python scripts; no network; subprocess only for rsvg-convert and fc-list (scripts/check.py:57,380). seed.py keeps a seed history in ~/.local/state (scripts/history.py:12); fix: --no-log, or ANTIALGORITHM_HISTORY set to a path you choose. numpy and Pillow are unpinned (scripts/pyproject.toml); fix: pin both.

## Safe install

Safe install (fixes applied):
git clone https://github.com/mankidev/antialgorithm && git -C antialgorithm checkout 8e00a8ef02820454e02553e4af3f2ab597122455, then remove antialgorithm/.git and antialgorithm/docs.
Scripts need: pip install numpy==2.5.5 pillow==13.0.0 (latest on PyPI 2026-12-15).
Claude Code: move the folder to ~/.claude/skills/antialgorithm. claude.ai: zip the folder (folder as zip root) and upload it under Customize > Skills. Hermes: move it to ~/.hermes/skills/.
Roll seeds with --no-log when you want no history file.

## YOLO install

YOLO (your own risk): skips the commit pin and the pinned packages.
claude plugin marketplace add mankidev/antialgorithm && claude plugin install antialgorithm@antialgorithm

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
