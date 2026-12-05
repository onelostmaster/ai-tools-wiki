# ECC (affaan-m/ECC, formerly everything-claude-code)

- **Type:** plugin
- **Category:** developer tools
- **Official URL:** https://github.com/affaan-m/ECC
- **GitHub repo:** https://github.com/affaan-m/ECC @ 4adeee6 (MIT; main 2026-11-19, version string 2.2.3)
- **Price:** Free, MIT (github.com, checked 2026-11-02); ECC Tools app for private repos from $19 per seat a month per README.md:85 (unconfirmed on its site)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-04

## Safety reason

Claude code read @4adeee6 (2026-12-04): safe with fixes. 28 hooks, no telemetry in hook code. The Stop hook runs `claude -p` (Haiku) on your transcript every 50 messages or at low context, even on minimal (scripts/hooks/session-end.js:226-236); fix ECC_SKIP_LLM_SUMMARY=1. .mcp.json starts chrome-devtools-mcp@1.10.1; fix: empty it. 328 skills (101k chars of descriptions) overflow the skill listing budget; fix: copy chosen skills only.

## Safe install

Safe install (fixes applied):
Recommended, skills only (no hooks, no MCP): git clone https://github.com/affaan-m/ECC && git -C ECC checkout 4adeee6, then copy only the skill folders a project needs into ~/.claude/skills/ (Windows: %USERPROFILE%\.claude\\skills\), e.g. kotlin-patterns, android-clean-architecture, python-patterns, verification-loop. Never copy skills/inherit-legacy-style or commands/skill-create.md (bare Bash in allowed-tools).
Full plugin: same clone at 4adeee6; replace ECC/.mcp.json with \{"mcpServers":\{\}\}; in ~/.claude/settings.json add env ECC_HOOK_PROFILE=minimal and ECC_SKIP_LLM_SUMMARY=1; /plugin marketplace add <absolute path to ECC>; /plugin install ecc@ecc; never run /auto-update or scripts/auto-update.js. A GitHub #ref pins only a branch or tag (Claude Code docs), and tag v2.2.3 is from 2026-10-01, so pin by the local clone.

## YOLO install

YOLO (your own risk): skips the pin, the minimal profile, the LLM-summary switch and the MCP edit.
/plugin marketplace add affaan-m/ECC, then /plugin install ecc@ecc (tracks main; 28 hooks on standard; 328 skills).

## Install notes

Ask the user before installing.
Claude Code: prefer the skills-only route; the full plugin's 328 skills crowd the skill listing (docs: code.claude.com/docs/en/skills, listing budget 1% of context; least-used descriptions dropped first).
Cloud threads: commit chosen skill folders into the repo's .claude/skills/.
Hermes: .hermes/README.md documents install.sh --target hermes --profile minimal (not reviewed, not tested).
Windows: Claude Code on Windows supported by the repo (not tested). Android: no.
