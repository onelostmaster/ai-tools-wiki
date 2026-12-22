# Mistral Vibe (CLI coding agent)

- **Type:** CLI
- **Category:** coding
- **Official URL:** https://github.com/mistralai/mistral-vibe
- **GitHub repo:** https://github.com/mistralai/mistral-vibe @ c3b1461 (main, 2026-12-18; Apache-2.0; PyPI mistral-vibe 3.2.7)
- **Price:** Free tool (Apache-2.0, checked 2026-12-21); Mistral API usage is paid
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @c3b1461: safe with fixes. Telemetry and crash reports are on by default (vibe/core/config/vibe_schema.py:1665-1666; README:80); fix: enable_telemetry = false in config.toml. Update checks are on (vibe_schema.py:1745); fix: enable_update_checks = false. Repo config cannot switch telemetry back on (vibe/core/config/_telemetry_off_only.py:4).

## Safe install

Safe install (fixes applied):
uv tool install mistral-vibe==3.2.7
In Vibe's config.toml set: enable_telemetry = false and enable_update_checks = false.
Use a Mistral API key with a spend limit.

## YOLO install

YOLO (your own risk): skips telemetry off, update checks off and the version pin.
uv tool install mistral-vibe && vibe

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
