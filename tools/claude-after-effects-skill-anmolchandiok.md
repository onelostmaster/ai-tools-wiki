# claude-after-effects-skill (AnmolChandiok)

- **Type:** skill
- **Category:** editing, generating videos
- **Official URL:** https://github.com/AnmolChandiok/claude-after-effects-skill
- **GitHub repo:** https://github.com/AnmolChandiok/claude-after-effects-skill @ 4c19026 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-10)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-07

## Safety reason

Claude code read @4c19026 (2026-12-07): one skill plus ExtendScript helpers, no hooks, keys or network calls. run_in_ae.sh:4-5,14 needs After Effects' "Allow Scripts to Write Files and Access Network" on and drives AE with osascript (macOS only); fix: turn that setting on only for the build and off after. On Windows the skill hands you a build.jsx to run yourself (README.md:54).

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/AnmolChandiok/claude-after-effects-skill, git checkout 4c19026, copy plugins/ae-editable-project/skills/ae-editable-project to %USERPROFILE%\.claude\\skills\\ae-editable-project\. Run the build.jsx it writes yourself in After Effects (File > Scripts > Run Script File); switch on "Allow Scripts to Write Files and Access Network" only while it runs. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and the scripting toggle: /plugin marketplace add AnmolChandiok/claude-after-effects-skill and leave AE's script network setting on.

## Install notes

Reviewed @4c19026 (Claude, 2026-12-07): use the Safe install. Turns a code-rendered video into an editable After Effects project; needs After Effects.
