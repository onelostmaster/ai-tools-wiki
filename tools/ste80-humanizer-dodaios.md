# STE80 Humanizer (Dodaios)

- **Type:** skill
- **Category:** writing, communication
- **Official URL:** https://github.com/Dodaios/ste80-humanizer
- **GitHub repo:** https://github.com/Dodaios/ste80-humanizer @ dc94757 (main, 2026-11-24; MIT; v4.1.0 in plugin.json)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @dc94757 (SKILL.md, 5 references, scripts/ste_check.py): safe with the pin. Markdown plus one standard-library Python checker with no network and no subprocess (scripts/ste_check.py:34-41 imports); no hooks; CI runs only the checker tests (.github/workflows/validate.yml). Unpinned installs track main; fix: pin the commit.

## Safe install

Safe install (fixes applied):
git clone https://github.com/Dodaios/ste80-humanizer && git -C ste80-humanizer checkout dc94757522792c4af70371a81a01465a6079ec28, then remove ste80-humanizer/.git (Windows PowerShell: Remove-Item -Recurse -Force ste80-humanizer\.git).
Claude Code: move the folder to ~/.claude/skills/ste80-humanizer.
claude.ai: zip the folder (folder as zip root) and upload it under Customize > Skills.
Hermes: move it to ~/.hermes/skills/.

## YOLO install

YOLO (your own risk): skips the commit pin.
claude plugin marketplace add Dodaios/ste80-humanizer && claude plugin install ste80-humanizer@ste80-humanizer

## Install notes

Ask the user before installing. Overlaps humanizer (blader, Install) and comm-v1. Full review: reviews.md in the wiki project files.
