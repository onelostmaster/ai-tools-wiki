# Reverse API Engineer (kalil0321)

- **Type:** CLI
- **Category:** scraping, developer tools
- **Official URL:** https://github.com/kalil0321/reverse-api-engineer
- **GitHub repo:** https://github.com/kalil0321/reverse-api-engineer @ ae71ced (main, 2026-12-21; MIT; PyPI reverse-api-engineer 0.18.0)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @ae71ced: safe with fixes. Agent mode, the default, runs the Claude SDK with bypassPermissions (src/reverse_api/auto_engineer.py:25); fix: use manual mode, where the engineer step runs with acceptEdits (engineer.py:323), or run agent mode only in a throwaway VM. Generated clients run code you have not read; fix: read each client before running it. Use only on sites whose terms allow automated access.

## Safe install

Safe install (fixes applied):
uv tool install reverse-api-engineer==0.18.0
Choose manual mode in the session menu (you browse, it captures and writes the client). Run agent mode only inside a throwaway VM with no personal logins.
Read every generated client before running it. Use only on sites whose terms allow automated access.

## YOLO install

YOLO (your own risk): skips the version pin and manual mode.
uv tool install reverse-api-engineer && reverse-api-engineer

## Install notes

Ask the user before installing. Not test-run. Not the same tool as REA (morluto/rea). Full review: reviews.md in the wiki project files.
