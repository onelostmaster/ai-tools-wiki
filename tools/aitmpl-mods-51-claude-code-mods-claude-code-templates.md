# aitmpl mods (51 Claude Code mods, Claude Code Templates)

- **Type:** plugin
- **Category:** developer tools
- **Official URL:** https://www.aitmpl.com/mods
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. Mods run inside Claude Code unsandboxed (see the Claude Code Mods row). The CLI copies a mod to .claude/skills/<name>/ from the main branch (mods/README.md:26); fix: copy from a pinned commit and run claude plugin validate. The 3 Jev mods send prompts to api.typesafe.ai when a key is set (jev-skill-suggestion/hooks/policy.ts:72); fix: provider "builtin".

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; claude plugin validate cct/cli-tool/components/mods/<category>/<name>; read hooks/; copy the folder to .claude/skills/<name>/. Kill switch "disableAllHooks": true or --safe-mode.

## YOLO install

YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/mods . Needs Claude Code 2.1.287+ in an interactive terminal.
