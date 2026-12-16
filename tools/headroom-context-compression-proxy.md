# Headroom (context compression proxy)

- **Type:** library
- **Category:** developer tools, Hermes add-ons
- **Official URL:** https://docs.headroomlabs.ai
- **GitHub repo:** https://github.com/headroomlabs-ai/headroom @ 7969f3b (main, 2026-12-15; Apache-2.0; PyPI headroom-ai 0.46.0)
- **Price:** Free (Apache-2.0, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @7969f3b: safe with fixes. A session beacon to Headroom Labs is on by default (headroom/telemetry/beacon.py:9-11); fix: HEADROOM_BEACON=off, DO_NOT_TRACK=1. Update check calls PyPI (update_check.py:15,37); fix: HEADROOM_UPDATE_CHECK=off. First run downloads models (offline.py:12); fix: HEADROOM_OFFLINE=1 once cached. Proxy binds 127.0.0.1 (cli/proxy.py:355).

## Safe install

Safe install (fixes applied):
Set first (Windows PowerShell: setx NAME VALUE; Linux/macOS: export NAME=VALUE): HEADROOM_BEACON=off, DO_NOT_TRACK=1, HEADROOM_UPDATE_CHECK=off.
Install pinned in its own venv: python -m venv headroom-venv, then headroom-venv/bin/pip install "headroom-ai[proxy]==0.46.0" (Windows: headroom-venv\\Scripts\\pip install "headroom-ai[proxy]==0.46.0").
Run: headroom proxy --port 8787 (binds 127.0.0.1 by default) and point the client's base URL at http://127.0.0.1:8787.
Hermes: copy plugins/hermes/headroom_retrieve from the repo at commit 7969f3b16b657f5a7538a089eeca218f8643fc9e to ~/.hermes/plugins/ and list it under plugins.enabled in ~/.hermes/config.yaml (that key is an allowlist: list the plugins you already use too).
Once models are cached, add HEADROOM_OFFLINE=1.

## YOLO install

YOLO (your own risk): skips the beacon, update-check and offline switches and the version pin.
pip install "headroom-ai[all]" && headroom proxy --port 8787

## Install notes

Ask the user before installing. Not test-run. README also offers `headroom wrap hermes`; we did not read wrap.py (4,600+ lines), so use the manual base-URL setup above. Full review: reviews.md in the wiki project files.
