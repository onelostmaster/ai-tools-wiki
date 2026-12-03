# aitmpl agents (424 subagent prompts, Claude Code Templates)

- **Type:** skill
- **Category:** agents, coding
- **Official URL:** https://www.aitmpl.com/agents
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02, grep of all 424 files): safe with fixes. Prompt text only; no hooks or MCP in the files. agents/expert-advisors/droid.md:22 tells the agent to run curl -fsSL https://app.factory.ai/cli | sh; fix: delete that line before copying, or skip droid.md.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read the agent file; copy it: cp cct/cli-tool/components/agents/<category>/<name>.md .claude/agents/. Skip droid.md or delete its curl | sh lines first.

## YOLO install

YOLO (your own risk): skips the read-through and the commit pin.
npx claude-code-templates@latest --agent <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/agents . Top downloads: frontend-developer 42k, code-reviewer 32k, ui-ux-designer 28k.
