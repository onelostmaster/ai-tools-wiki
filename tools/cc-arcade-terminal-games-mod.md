# cc-arcade (terminal games mod)

- **Type:** plugin
- **Category:** 3D and games
- **Official URL:** https://github.com/sezaakgun/cc-arcade
- **GitHub repo:** https://github.com/sezaakgun/cc-arcade (vendored in davila7/claude-code-templates @ 26a999b, mods/games/cc-arcade, v0.2.0, MIT)
- **Price:** Free (MIT, vendored LICENSE, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @26a999b (2026-12-02, vendored copy): safe with fixes. Pure TypeScript game logic; no network, file or shell calls in hooks/. Runs inside Claude Code like every mod; fix: claude plugin validate before copying and keep the pinned copy.

## Safe install

Safe install (fixes applied):
Claude Code / Windows (terminal with mouse, 2.1.287+): git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; claude plugin validate cct/cli-tool/components/mods/games/cc-arcade; cp -r cct/cli-tool/components/mods/games/cc-arcade .claude/skills/; run /arcade.

## YOLO install

YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod games/cc-arcade

## Install notes

Ask the user before installing. The other 14 game mods on aitmpl (2048, chess, doom, tetris...) are single-game versions; see the aitmpl mods row.
