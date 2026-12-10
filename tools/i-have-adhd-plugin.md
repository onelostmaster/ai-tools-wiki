# i-have-adhd plugin

- **Type:** plugin
- **Category:** Notion and productivity
- **Official URL:** https://github.com/ayghri/i-have-adhd
- **GitHub repo:** [https://github.com/ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) @ e32d020 (main; plugin 0.5.0, tag v0.5.0 = 8347fdd; reviewed v0.4.1 = 1ecea19; MIT; 65.8k stars, checked 2026-12-09)
- **Price:** Free (MIT)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude (a project tool scout, read before install, v0.4.1, 2026-10-30): safe. Markdown plus a local-only opt-in hook; MIT. Claude (diff read v0.4.1 to main e32d020, 2026-12-09): still safe. skills/i-have-adhd/[SKILL.md](http://SKILL.md) unchanged; the SessionStart hook (hooks/hooks.json, hooks/always-on.mjs:49-77) only reads the local flag file ~/.claude/.i-have-adhd-always and prints [SKILL.md](http://SKILL.md); no network, exits 0 on any error. [SKILL.md](http://SKILL.md) sets disable-model-invocation: true, so nothing runs until /i-have-adhd or the flag file.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): claude plugin marketplace add ayghri/i-have-adhd, then claude plugin install i-have-adhd@i-have-adhd ([INSTALL.md:121](http://INSTALL.md:121)-126; the marketplace tracks main, reviewed at e32d020: re-read hooks/ before running claude plugin update). Optional always-on: create the empty file %USERPROFILE%.claude.i-have-adhd-always; delete it to turn always-on off. Other platforms: follow [INSTALL.md](http://INSTALL.md) for that platform from the same repo; never a fork found by search.

## YOLO install

Not offered

## Install notes

Safe: installed on the M18 laptop for Claude Code (user scope, 2026-12-09) with always-on on.
Use /i-have-adhd, or the flag file for every session; "stop adhd mode" turns it off for one session.
