# Voicebox (jamiepine)

- **Type:** app
- **Category:** voice and audio
- **Official URL:** https://voicebox.sh
- **GitHub repo:** https://github.com/jamiepine/voicebox @ 1620fa4 (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-01)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki code read @1620fa4 (2026-12-01): safe with fixes. The backend binds 127.0.0.1 by default (backend/main.py:18, backend/server.py:284); --host 0.0.0.0 opens it to your network. The app checks GitHub for a signed update on every launch (app/src/App.tsx:103; tauri/src-tauri/tauri.conf.json:67-69, minisign key) and installs only on your click. Models download from huggingface.co on first use (backend/services/setup.py:221). No analytics library in app, backend or tauri. RESPONSIBLE_USE.md: clone only voices you own or have consent for.

## Safe install

Safe install (fixes applied):
Windows: install from github.com/jamiepine/voicebox/releases (signed build) or voicebox.sh/download; start it only with the default host, never --host 0.0.0.0; download the models once, then work offline if you want zero network; decline update prompts until a release is reviewed. Clone only your own voice or one you have written consent for. Android, claude.ai, Claude Code, Hermes: no.

## YOLO install

YOLO (your own risk): skips localhost-only and the update hold.
Install the latest release, accept updates, and start the server with --host 0.0.0.0 for other devices.

## Install notes

Safe, but ask the user before installing.
Windows desktop app from GitHub Releases or voicebox.sh.
