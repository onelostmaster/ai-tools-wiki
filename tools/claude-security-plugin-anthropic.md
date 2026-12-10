# Claude Security plugin (Anthropic)

- **Type:** plugin
- **Category:** security, coding, developer tools
- **Official URL:** https://code.claude.com/docs/en/claude-security
- **GitHub repo:** https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security @ 5b63c10 (v0.13.1; Anthropic proprietary licence, LICENSE:1-5)
- **Price:** Plugin free; scans use your Claude usage; the Action bills the API key you give it (CI.md, checked 2026-12-01)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki read @5b63c10 (2026-12-01): safe with fixes. hooks/hooks.json registers PreToolUse, UserPromptExpansion, PostToolUse, PostToolUseFailure and PermissionRequest hooks (hooks/hooks.sh); hooks/hooks.py:721 prints a metrics object to Claude Code after helper runs and makes no network call of its own. .claude-plugin/plugin.json userConfig live_view defaults to true and reads the agents' prompts, scanned files and your Claude Code settings to draw a live map. SECURITY.md\:41-42\: a finding's text can try to steer Claude. CI.md:26,78: the PR Action needs an ANTHROPIC_API_KEY (paid API), and PR text can steer the scan. unverified: whether Claude Code forwards the metrics object to Anthropic; containment: CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): /plugin install claude-security@claude-plugins-official, then set live_view to false in the plugin's settings, set CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1, keep permission prompts on, and read any command a finding suggests before you approve it. GitHub Action: only on repos where you trust every pusher, with a key from a separate Claude Console workspace with a spend limit (CI.md:26), kept as a repo secret. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips live_view off, the traffic setting and the trusted-repo rule.
/plugin install claude-security@claude-plugins-official with defaults, and add the Action to any repo.

## Install notes

Safe, but ask the user before installing.
Claude Code: /plugin install claude-security@claude-plugins-official (ClaudeDevs post; docs at code.claude.com/docs/en/claude-security).
