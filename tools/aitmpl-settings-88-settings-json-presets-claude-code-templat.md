# aitmpl settings (88 settings.json presets, Claude Code Templates)

- **Type:** plugin
- **Category:** developer tools, security
- **Official URL:** https://www.aitmpl.com/settings
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. permissions/development-mode.json allows Bash(python:*), Bash(node:*), Bash(docker:*), Bash(pip:*) with no prompt, so any code runs; fix: never apply it. allow-git-operations.json allows Bash(git push:*); fix: drop that entry. Status lines run scripts (statusline/context-monitor.json runs context-monitor.py); fix: read the script first.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read the preset; merge only the keys you need into .claude/settings.json by hand. Never development-mode.json; remove Bash(git push:*) from allow-git-operations.json. Keep the mirror's safe-defaults/claude-settings.json deny list on top.

## YOLO install

YOLO (your own risk): skips the hand merge and the preset exclusions.
npx claude-code-templates@latest --setting <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/settings . Most used: statusline/context-monitor (16k), environment/performance-optimization, telemetry/disable-telemetry (DISABLE_TELEMETRY=1).
