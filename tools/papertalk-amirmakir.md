# papertalk (AmirMakir)

- **Type:** plugin
- **Category:** generating videos, voice and audio, research
- **Official URL:** https://github.com/AmirMakir/papertalk
- **GitHub repo:** https://github.com/AmirMakir/papertalk @ 036cfb6 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-26); Remotion license applies to rendering; ElevenLabs optional (price not checked)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-30

## Safety reason

Claude code read @036cfb6 (2026-12-30): a plugin whose local stdio MCP server runs only its own scripts (mcp/server.mjs:21); exact npm pins and npm ci from scripts/npm-lock.json (papertalk.mjs:73); free Kokoro voice by default. Fixes: README.md:20,35 installs from the marketplace with auto-update, so add your clone at 036cfb6 instead; voice.mjs:89 spends ElevenLabs credits when a key is set, so leave it empty; fonts load from Google at render.

## Safe install

Safe install (fixes applied): Claude Code on your PC (Node 20+): git clone https://github.com/AmirMakir/papertalk, git checkout 036cfb6, then claude plugin marketplace add <clone path> and claude plugin install papertalk@papertalk; keep marketplace auto-update off. Leave the ElevenLabs key empty and use the free voice. The first run downloads about 1 GB (Remotion, Kokoro). Android: no.

## YOLO install

YOLO (your own risk): skips the fixes: /plugin install papertalk --marketplace AmirMakir/papertalk with auto-update on, and an ElevenLabs key.

## Install notes

Reviewed @036cfb6 (Claude, 2026-12-30): use the Safe install. Turns a paper, blog post or X post into a 1-4 minute 16:9 explainer video in Remotion, voiced locally with Kokoro or with ElevenLabs.
