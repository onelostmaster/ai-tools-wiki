# Bob (3D engine for agents, Bndrwe)

- **Type:** CLI
- **Category:** 3D and games, creative tools
- **Official URL:** https://github.com/Bndrwe/bob
- **GitHub repo:** https://github.com/Bndrwe/bob @ cdb2613 (main, 2026-12-21; MIT; prebuilt static binary)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-21

## Safety reason

Installer and MCP wrapper read @cdb2613; the engine ships as a prebuilt binary, not rebuilt or read, so it is unverified. tools/install.sh:15-18 downloads the latest release with no checksum check, though dist/SHA256SUMS exists (it matches dist/bob-linux-x86_64 at this commit).

## Safe install

Unreviewed: contain it: take dist/bob-linux-x86_64 from the pinned commit cdb261336e2c0286ad12db4316a3606a3cc390ab, check sha256 052839be3beac0a58e55f1e5ab971eaac10d49d6c1c9f2dffc4448f7409ce711, and run it only in a throwaway container with no network. Do not use tools/install.sh. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Not fully reviewed: the engine binary is unverified. Ask Claude to review a source build before installing.
