# prompt-cache-control mod (aitmpl)

- **Type:** plugin
- **Category:** developer tools
- **Official URL:** https://www.aitmpl.com/component/mods/observability/prompt-cache-control
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. No network or shell calls; it only reads the session transcript ($.fs.read, hooks/prompt-cache-control.tsx:144,163). Runs inside Claude Code like every mod; fix: claude plugin validate before copying and keep the pinned copy.

## Safe install

Safe install (fixes applied):
Claude Code / Windows (terminal, 2.1.287+): git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; claude plugin validate cct/cli-tool/components/mods/observability/prompt-cache-control; cp -r cct/cli-tool/components/mods/observability/prompt-cache-control .claude/skills/. Kill switch "disableAllHooks": true.

## YOLO install

YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod observability/prompt-cache-control

## Install notes

Ask the user before installing. /cache opens its pane.
