# Actionbook rust-skills plugin

- **Type:** plugin
- **Category:** developer tools
- **Official URL:** https://github.com/actionbook/rust-skills
- **GitHub repo:** [https://github.com/actionbook/rust-skills](https://github.com/actionbook/rust-skills) @ 5c40d3a (license not declared on GitHub; pushed 2026-08-23)
- **Price:** Free (no license declared)
- **Decision:** Skip
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

No fix: GitHub shows no license, so its skill texts can't be copied into a project. Codex Sol (pinned files read 2026-12-09): caution. The plugin declares a UserPromptSubmit shell hook and an MCP helper launched with a floating npx -y @actionbookdev/mcp@latest; not installing the plugin avoids both. Individual skill texts (coding-guidelines, m01-ownership) are plain reference.

## Safe install

Safe install (fixes applied):
No plugin install (that skips the UserPromptSubmit hook and the floating @latest MCP helper). Read single skill files, such as coding-guidelines, on GitHub at commit 5c40d3a as reference only; copy none into a repo, since GitHub shows no license.

## YOLO install

Not offered

## Install notes

Caution: read the Safety reason and ask the user before installing.
Skip the plugin. Read single skill texts as reference only.
