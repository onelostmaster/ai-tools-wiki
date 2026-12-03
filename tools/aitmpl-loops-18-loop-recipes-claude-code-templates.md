# aitmpl loops (18 /loop recipes, Claude Code Templates)

- **Type:** skill
- **Category:** automation, coding
- **Official URL:** https://www.aitmpl.com/loops
- **GitHub repo:** https://github.com/davila7/claude-code-templates @ 26a999b (committed 2026-12-02 16:16 ET; npm claude-code-templates 1.33.1; MIT)
- **Price:** Free (MIT, github.com/davila7/claude-code-templates LICENSE, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @26a999b (2026-12-02): safe with fixes. Loops are markdown with a /loop line. --loop also installs every component the loop names (bin/create-claude-config.js:36), e.g. build-test-fix pulls hook testing/test-runner; fix: copy only the .md and run its /loop line by hand. Default intervals of 10m repeat model calls; fix: keep the stop condition and cap runs.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: git init cct && git -C cct fetch --depth 1 https://github.com/davila7/claude-code-templates 26a999b59e82b07c191652b4c2b782c841976fff && git -C cct checkout FETCH_HEAD; read cct/cli-tool/components/loops/<category>/<name>.md; paste its /loop line yourself with a stop condition; install none of its named components unless they pass their own row.

## YOLO install

YOLO (your own risk): skips the component check.
npx claude-code-templates@latest --loop <category>/<name>

## Install notes

Ask the user before installing. Browse: https://github.com/davila7/claude-code-templates/tree/26a999b/cli-tool/components/loops
