# aitmpl hooks (65 hook recipes, Claude Code Templates)

- **Type:** plugin
- **Category:** developer tools, automation
- **Official URL:** https://www.aitmpl.com/hooks
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. 16 hooks use $CLAUDE_TOOL_FILE_PATH (e.g. hooks/git-workflow/smart-commit.json), not in the Claude Code hooks docs (input comes as JSON on stdin), so they run as no-ops; fix: read tool_input.file_path from stdin with jq. smart-commit commits every edit; fix: do not install it. Webhook hooks post to the URL in SLACK_WEBHOOK_URL etc.; fix: set it as a secret.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read the hook JSON; rewrite $CLAUDE_TOOL_FILE_PATH as $(jq -r .tool_input.file_path) from stdin; merge into .claude/settings.json "hooks" by hand. Never smart-commit. Kill switch: "disableAllHooks": true.

## YOLO install

YOLO (your own risk): skips the read-through, the stdin rewrite and the smart-commit exclusion.
npx claude-code-templates@latest --hook <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/hooks . Hooks docs: https://code.claude.com/docs/en/hooks
