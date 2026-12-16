# unslop-anything (AI-looking UI fixer)

- **Type:** skill
- **Category:** design, frontend
- **Official URL:** https://github.com/erkamyaman/unslop-anything
- **GitHub repo:** https://github.com/erkamyaman/unslop-anything @ 7187fca (main, 2026-12-14; MIT; npm unslop-anything 4.0.0, no gitHead)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @7187fca: safe with fixes. Detector scripts only read files: no network, no child_process (grep of cli/ and skills/). An optional hook adds a PostToolUse entry to ~/.claude/settings.json (cli/hook.js:36-37); fix: skip `unslop-anything hook`. npx with no version pulls latest and npm 4.0.0 has no gitHead; fix: copy the skill folder at the pinned commit.

## Safe install

Safe install (fixes applied):
git clone https://github.com/erkamyaman/unslop-anything && git -C unslop-anything checkout 7187fca7e685ff74ec77895a3c621ce8d6296986
Claude Code: copy unslop-anything/skills/unslop-anything to ~/.claude/skills/unslop-anything (the detector needs Node).
Hermes: copy the same folder to ~/.hermes/skills/.
Do not run `npx unslop-anything hook`.

## YOLO install

YOLO (your own risk): skips the commit pin and adds the edit hook.
npx unslop-anything && npx unslop-anything hook

## Install notes

Ask the user before installing. Not test-run. Full review: reviews.md in the wiki project files.
