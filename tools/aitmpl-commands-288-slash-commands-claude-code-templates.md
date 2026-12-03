# aitmpl commands (288 slash commands, Claude Code Templates)

- **Type:** skill
- **Category:** developer tools, coding
- **Official URL:** https://www.aitmpl.com/commands
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. 250 of 348 command files list bare Bash in allowed-tools (e.g. commands/utilities/code-review.md:2), which Claude Code docs say runs without asking for that turn; fix: delete Bash from allowed-tools or scope it (Bash(git diff:*)). 189 files run !`...` lines at load (mostly git status/log); fix: "disableSkillShellExecution": true.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read the file; remove "Bash" from its allowed-tools line (or scope it, e.g. Bash(git diff:*)); copy to .claude/commands/. Optional: "disableSkillShellExecution": true in settings stops !`cmd` lines.

## YOLO install

YOLO (your own risk): skips the allowed-tools edit and the commit pin.
npx claude-code-templates@latest --command <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/commands . Docs on allowed-tools and disableSkillShellExecution: https://code.claude.com/docs/en/slash-commands
