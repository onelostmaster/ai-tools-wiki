# aitmpl skills (990 skills, Claude Code Templates)

- **Type:** skill
- **Category:** developer tools, research
- **Official URL:** https://www.aitmpl.com/skills
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @26a999b (2026-12-02, grep of 3,231 files): safe with fixes. 31 SKILL.md files list bare Bash in allowed-tools (runs without asking for that turn, per Claude Code docs); fix: remove or scope it. 76 skills come from third-party repos pinned by commit (external-skill.js:239). Bundled scripts run only when Claude calls them; fix: read scripts/ first.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read SKILL.md and any scripts/; remove or scope Bash in allowed-tools; copy the folder to .claude/skills/<name>/. Use the upstream wiki row when one exists.

## YOLO install

YOLO (your own risk): skips the read-through, the allowed-tools edit and the commit pin.
npx claude-code-templates@latest --skill <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/skills . Already in the wiki: /mnt/project-files/skills-wiki/aitmpl/already-in-wiki.json.
