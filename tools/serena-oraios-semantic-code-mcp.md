# Serena (oraios, semantic code MCP)

- **Type:** MCP
- **Category:** coding, developer tools
- **Official URL:** https://github.com/oraios/serena
- **GitHub repo:** https://github.com/oraios/serena @ 46f5dca (2026-11-27; PyPI serena-agent 2.1.0; MIT)
- **Price:** Free (MIT, github.com, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @46f5dca (2026-12-02): safe with fixes. Ships execute_shell_command (src/serena/tools/cmd_tools.py:27); fix: excluded_tools: [execute_shell_command] in serena_config.yml. Dashboard opens on launch (serena_config.template.yml:52-65); fix: web_dashboard_open_on_launch: false (binds 127.0.0.1, line 86). Fetches language servers on first use (src/solidlsp/language_servers/common.py); fix: run it in the cloud session.

## Safe install

Safe install (fixes applied):
Claude Code: claude mcp add serena -- uvx --from git+https://github.com/oraios/serena@46f5dca7a0847be965bee988b4efa3ca14cedb3b serena start-mcp-server --context claude-code --project "$(pwd)"; then in ~/.serena/serena_config.yml set excluded_tools: [execute_shell_command] and web_dashboard_open_on_launch: false.

## YOLO install

YOLO (your own risk): skips the shell-tool exclusion, the dashboard setting and the commit pin.
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context claude-code --project "$(pwd)"

## Install notes

Ask the user before installing. Config template: src/serena/resources/serena_config.template.yml.
