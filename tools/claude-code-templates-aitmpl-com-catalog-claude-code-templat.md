# Claude Code Templates (aitmpl.com catalog + claude-code-templates CLI)

- **Type:** CLI
- **Category:** developer tools, agents
- **Official URL:** https://www.aitmpl.com/
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. Install tracking on by default to www.aitmpl.com (cli-tool/src/tracking-service.js:25; fix CCT_NO_TRACKING=true). Components come from the main branch whatever the CLI version (src/index.js:330,471,946; fix: copy from a pinned commit). Sentry only with CCT_ERROR_REPORTING=true (error-reporting.js:26). Local dashboards bind 127.0.0.1 (local-server-guard.js:13). No postinstall.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: set CCT_NO_TRACKING=true first, then search only: npx claude-code-templates@1.33.1 --search "<words>" (installs nothing).
To add a component, skip the installer: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD, read the file, then copy it into .claude/ (agents/, commands/, skills/) by hand. Leave CCT_ERROR_REPORTING unset. --analytics and --chats stay on 127.0.0.1.

## YOLO install

YOLO (your own risk): skips the tracking opt-out and the commit pin.
npx claude-code-templates@latest --agent <category/name> (or --command, --mcp, --setting, --hook, --skill, --mod, --loop, --plugin).

## Install notes

Ask the user before installing. Search: https://www.aitmpl.com/ or npx claude-code-templates@1.33.1 --search "<words>". Catalog JSON: https://www.aitmpl.com/api/v1/catalog.json (schema 1.1.0, generated 2026-11-30). The site shows a "skillspector" scan per component; it is a heuristic (it marks Anthropic's own skill-creator CRITICAL), so it is not a review. Map + compare files: /mnt/project-files/skills-wiki/aitmpl/.
