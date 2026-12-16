# 100x (100x-engineer-skill)

- **Type:** skill
- **Category:** coding, developer tools
- **Official URL:** https://github.com/DeadInternetStudios/100x-engineer-skill
- **GitHub repo:** https://github.com/DeadInternetStudios/100x-engineer-skill @ 4cb0858 (main, 2026-12-16; MIT; release v0.1.8)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @4cb0858 (package.json, lib/, plugin, install docs): safe with fixes. No runtime dependencies and no telemetry; local servers bind 127.0.0.1 (lib/morning-server.mjs:58,268). The optional review.command judge runs the project's npm test, build and lint with your permissions (plugins/100x/README.md:66); fix: set it only on projects you wrote. Release tarball has a published SHA-256 (docs/install.md:31-39).

## Safe install

Safe install (fixes applied):
Needs Node 22+. macOS/Linux: curl -fsSLO https://github.com/DeadInternetStudios/100x-engineer-skill/releases/download/v0.1.8/100x-engineer-skill-0.1.8.tgz && echo "de36d8e807046b9cfa96eeb0780e8398fbc2b232a0294284952c487565afa588 100x-engineer-skill-0.1.8.tgz" | shasum -a 256 -c - && npm install -g ./100x-engineer-skill-0.1.8.tgz && 100x install
Windows PowerShell: download the same file, check it with Get-FileHash 100x-engineer-skill-0.1.8.tgz -Algorithm SHA256 against the hash above, then npm install -g .\\100x-engineer-skill-0.1.8.tgz and 100x install.
Set review.command only on projects you wrote.

## YOLO install

YOLO (your own risk): skips the checksum and the review.command rule.
git clone https://github.com/DeadInternetStudios/100x-engineer-skill && ./100x-engineer-skill/scripts/install.sh

## Install notes

Ask the user before installing. Not test-run. `100x install` links skills into ~/.agents/skills, which 23 apps read (README). Full review: reviews.md in the wiki project files.
