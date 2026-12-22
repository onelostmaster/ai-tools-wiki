# Claudian (Claude Code inside Obsidian)

- **Type:** plugin
- **Category:** Notion and productivity, coding
- **Official URL:** https://github.com/YishenTu/claudian
- **GitHub repo:** https://github.com/YishenTu/claudian @ 0cccf75 (main, 2026-12-21; MIT; plugin 2.3.62)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @0cccf75: safe with fixes. Default permission mode is Claude Code auto (src/app/settings/defaultSettings.ts:16; src/providers/claude/permissionModes.ts:11,36); fix: set Manual in the plugin settings. YOLO maps to bypassPermissions (permissionModes.ts:18-21); fix: never pick it. The postinstall script only copies .env.local.example (scripts/postinstall.mjs:21-23).

## Safe install

Safe install (fixes applied):
Needs Obsidian desktop and Claude Code signed in. Download main.js, manifest.json and styles.css from the 2.3.62 GitHub release into <vault>/.obsidian/plugins/claudian/ and enable it.
In Claudian settings set the permission mode to Manual; never choose YOLO. Use a vault with no secrets in it.

## YOLO install

YOLO (your own risk): skips Manual mode.
Install from the release and keep the default Auto mode.

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
