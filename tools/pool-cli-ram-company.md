# Pool CLI (ram-company)

- **Type:** CLI
- **Category:** creative tools, agents
- **Official URL:** https://pool.day/cli
- **GitHub repo:** https://github.com/ram-company/pool-cli @ 4ff8731 (Apache-2.0 plus POOLKIT-TERMS.md)
- **Price:** Free CLI (Apache-2.0 plus POOLKIT-TERMS.md, checked 2026-12-01)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @4ff8731 (2026-12-01): safe with fixes, but it does not run on Windows or Android: install.sh:51-56 stops on anything but macOS 26+ on Apple silicon. Telemetry is on by default: one event per command to telemetry.pool.day with a random install id (Sources/pool/TelemetryCommand.swift:82-85); pool telemetry disable, DO_NOT_TRACK=1 or POOL_TELEMETRY=0 turns it off. README.md:141: it downloads its default model once (about 376 MB, checksummed); photos leave the Mac only with a remote provider and --accept-upload (README.md:143).

## Safe install

Safe install (fixes applied):
macOS 26+ on Apple silicon only: brew install ram-company/tap/pool (README.md:44), not the curl | bash route; run pool telemetry disable before the first command; keep the local models and never pass --accept-upload. Windows, Android, claude.ai, Claude Code on Windows, Hermes: no.

## YOLO install

YOLO (your own risk): skips telemetry off and the Homebrew route.
The site's curl | bash installer (pool.day/cli), telemetry left on.

## Install notes

Safe, but ask the user before installing.
macOS only; no Windows or Android build.
