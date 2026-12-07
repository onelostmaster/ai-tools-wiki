# cinematic-skill (Moh4696)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/Moh4696/cinematic-skill
- **GitHub repo:** https://github.com/Moh4696/cinematic-skill @ bf43556 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-10)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @bf43556 (2026-12-06): no hooks or keys. Fixes: the README's curl|bash line (install.sh:5) clones main into ~/.cinematic-skill and links every agent found, so clone at the pin and run ./install.sh --claude --copy instead; requirements.txt:4-7 are unpinned, so install the versions given below. Scripts fetch fonts (get_fonts.py:23-24), maps (make_map.py:9) and Wikimedia Commons images (SKILL.md:23); ffmpeg runs as argument lists.

## Safe install

Safe install (fixes applied): Windows (Git Bash or WSL): git clone https://github.com/Moh4696/cinematic-skill, git checkout bf43556, ./install.sh --claude --copy (no curl|bash, no other agents). Python venv: pip install skia-python==144.1 "numpy>=1.24,<3" "pillow>=10,<12" "scipy>=1.10,<2"; ffmpeg on PATH. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit, copy install and version pins: curl -fsSL https://raw.githubusercontent.com/Moh4696/cinematic-skill/main/install.sh | bash, then pip install -r requirements.txt.

## Install notes

Reviewed @bf43556 (Claude, 2026-12-06): use the Safe install. Narrated documentary-style films drawn by code (skia), with archive photos, maps and captions.
