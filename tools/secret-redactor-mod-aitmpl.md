# secret-redactor mod (aitmpl)

- **Type:** plugin
- **Category:** security, developer tools
- **Official URL:** https://www.aitmpl.com/component/mods/security/secret-redactor
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. No network; one tool.call hook. Built-in patterns cover AWS, Anthropic, OpenAI, GitHub, Google, Stripe, Slack, JWT, private keys (hooks/secret-redactor.ts:36-44) but not Notion, Firecrawl or ElevenLabs keys; fix: add them in the patterns option. Withholds output if redaction fails (README).

## Safe install

Safe install (fixes applied):
Claude Code / Windows (terminal, 2.1.287+): git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; claude plugin validate cct/cli-tool/components/mods/security/secret-redactor; cp -r cct/cli-tool/components/mods/security/secret-redactor .claude/skills/; in ~/.claude/settings.json add "pluginConfigs": \{"secret-redactor@skills-dir": \{"options": \{"patterns": "\\\\bntn_[A-Za-z0-9]\{40,\}\\\\b,\\\\bfc-[0-9a-f]\{32\}\\\\b,\\\\bsk_[0-9a-f]\{48\}\\\\b"\}\}\}.

## YOLO install

YOLO (your own risk): skips validate, the commit pin and the extra patterns.
npx claude-code-templates@latest --mod security/secret-redactor

## Install notes

Ask the user before installing. Options are read from user settings only (mods/README.md "Options").
