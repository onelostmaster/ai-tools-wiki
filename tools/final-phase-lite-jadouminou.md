# final-phase-lite (Jadouminou)

- **Type:** skill
- **Category:** editing, generating videos
- **Official URL:** https://github.com/Jadouminou/final-phase-lite
- **GitHub repo:** https://github.com/Jadouminou/final-phase-lite @ bf3114a (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-18)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-12

## Safety reason

Claude code read @bf3114a (2026-12-12): local window on 127.0.0.1 only, with host and origin checks (server.mjs:406,433,509). It drives headless claude -p in dontAsk mode with Bash, Write and Edit allowed (lib/agents/claude.mjs:39-46), so Bash runs without prompts; your own deny rules still apply (claude.mjs:37-38). Fix: put deny rules in the video project first. install.mjs writes its skill into your global skills folder (install.mjs:81-83).

## Safe install

Safe install (fixes applied): Windows, Node 20+, Claude Code: git clone https://github.com/Jadouminou/final-phase-lite, git checkout bf3114a. Before first use, copy the wiki's safe-defaults/claude-settings.json into the video project's .claude\\settings.json so its deny rules bind the headless Bash. Run node install.mjs only if you accept a global skill; otherwise start it with node server.mjs <video folder>. Pin hyperframes in the project's package.json. Android: no.

## YOLO install

YOLO (your own risk): skips the deny rules and pin: clone main and say install this for me.

## Install notes

Reviewed @bf3114a (Claude, 2026-12-12): use the Safe install. Local preview window for videos Claude edits (HyperFrames): watch, pause, tell Claude what to change.
