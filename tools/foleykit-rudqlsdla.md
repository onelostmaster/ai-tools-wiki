# foleykit (rudqlsdla)

- **Type:** library
- **Category:** voice and audio, generating videos
- **Official URL:** https://rudqlsdla.github.io/foleykit
- **GitHub repo:** https://github.com/rudqlsdla/foleykit @ 22d71fe (MIT code, CC0 sounds; v0.2.0)
- **Price:** Free: MIT code, CC0 sounds (LICENSE, LICENSE-SOUNDS.md, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-04

## Safety reason

the wiki code read @22d71fe (2026-12-02): safe with fixes. The Python package makes no network or shell calls (numpy, scipy, soundfile only; --set values parsed with ast.literal_eval, cli.py:15). Fixes: the README git install is unpinned, so pin @22d71fe; the web player fetches long sounds from rudqlsdla.github.io (scripts/templates/player.ts:42), so serve exported files yourself; build the skill from scripts/templates/SKILL.md, not the site's skill.zip.

## Safe install

Safe install (fixes applied):
Claude Code, Windows, Hermes: python -m pip install "git+https://github.com/rudqlsdla/foleykit@22d71fe" in a virtual environment; render to files with foleykit render or foleykit export --out sounds. For web apps, serve the exported files yourself instead of the site URLs. Use scripts/templates/SKILL.md from the pinned commit instead of downloading skill.zip. claude.ai, Android: no.

## YOLO install

YOLO (your own risk): skips the pin, self-hosted audio and the repo copy of the skill.
pip install "git+https://github.com/rudqlsdla/foleykit", npx shadcn add the site registry files, download skill.zip from the site.

## Install notes

Safe, but ask the user before installing.
Python 3.10+ package with a CLI (foleykit find, render, export); optional shadcn player for web apps.
