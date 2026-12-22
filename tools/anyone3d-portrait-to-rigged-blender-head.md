# Anyone3D (portrait to rigged Blender head)

- **Type:** skill
- **Category:** 3D and games, creative tools
- **Official URL:** https://github.com/CharlieDreemur/Anyone3D
- **GitHub repo:** https://github.com/CharlieDreemur/Anyone3D @ 3cb891e (main, 2026-12-16; MIT)
- **Price:** Free skill (MIT); Tripo API is paid (checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @3cb891e: safe with fixes. The mesh step sends the portrait to Tripo with TRIPO_API_KEY (scripts/tripo.py:31-33); fix: use only photos of yourself or people who agreed, and a Tripo key with a spend cap. Pillow is an open range (requirements.txt:1); fix: pin pillow==13.0.0. three is pinned 0.187.0 (package.json).

## Safe install

Safe install (fixes applied):
git clone https://github.com/CharlieDreemur/Anyone3D ~/.claude/skills/anyone3d && git -C ~/.claude/skills/anyone3d checkout 3cb891e30a002d7b62c56559859a10bafbe1e032
pip install pillow==13.0.0 in a venv; npm ci in the folder.
Set TRIPO_API_KEY with a spend cap. Use only photos of yourself or people who agreed.

## YOLO install

YOLO (your own risk): skips the commit pin and the Pillow pin.
git clone https://github.com/CharlieDreemur/Anyone3D ~/.claude/skills/anyone3d

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
