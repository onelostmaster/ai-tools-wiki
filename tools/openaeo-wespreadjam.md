# OpenAEO (wespreadjam)

- **Type:** plugin
- **Category:** research, building a site
- **Official URL:** https://github.com/wespreadjam/openaeo
- **GitHub repo:** https://github.com/wespreadjam/openaeo @ c2ceed6 (MIT; plugin v1.2.1)
- **Price:** Free, MIT (LICENSE, checked 2026-12-02); audits use your Claude usage
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

the wiki code read @c2ceed6 (2026-12-02): safe with fixes. No hooks (.claude-plugin/plugin.json). site_check.py fetches only the domain you give it, with normal TLS checks (skills/openaeo/scripts/site_check.py:62,75-78). jam_handoff.py builds a request file and has no network call. SKILL.md:65 runs one claude -p per buyer question (20-30 per audit) from an empty temp folder, which uses your Claude usage; SKILL.md:142 adds one labelled ad for the maker (Jam) at the end of the report; SKILL.md:30 asks before anything that costs money, posts, emails or changes the live site.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): claude plugin marketplace add wespreadjam/openaeo, then claude plugin install openaeo@jam; check that the installed copy is at c2ceed6 and say no to plugin updates until a new review. Run an audit only when you want one (20-30 claude -p calls); skip the Jam handoff step. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips the commit check and the update hold.
claude plugin marketplace add wespreadjam/openaeo and claude plugin install openaeo@jam, updates on.

## Install notes

Safe, but ask the user before installing.
Claude Code plugin: claude plugin marketplace add wespreadjam/openaeo, then claude plugin install openaeo@jam.
