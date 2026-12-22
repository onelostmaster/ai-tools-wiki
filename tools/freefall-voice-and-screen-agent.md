# Freefall (voice and screen agent)

- **Type:** app
- **Category:** automation, agents
- **Official URL:** https://github.com/walidboulanouar/freefall
- **GitHub repo:** https://github.com/walidboulanouar/freefall @ 67d3757 (main, 2026-12-18; MIT; release 0.3.0)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21); model API costs are yours
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @67d3757: safe with fixes. Starts in dry run, injects nothing until you confirm live mode (cli.py:1486-1488); a safety gate asks before sends, deletes, payments and sign-ins (safety/gate.py:1-24). Local logs keep typed text (telemetry.py:1-5); fix: delete runs/ after use. Updates only on request, Ed25519-signed (update.py:1-20). Windows MSI is unsigned (README); fix: build from the pinned commit.

## Safe install

Safe install (fixes applied):
Windows, Python 3.11+: git clone https://github.com/walidboulanouar/freefall && git -C freefall checkout 67d375713405aab12cea4bc5eadab121d822af71
python -m venv ff-venv, then ff-venv\\Scripts\\pip install -e freefall (deps are exact pins in pyproject.toml).
Use a model API key with a monthly spend cap. Run in dry run first; never pass --yes-live. Delete the runs/ folder after each session (it holds typed text).

## YOLO install

YOLO (your own risk): skips the commit pin, the source build and the dry-run first step.
Install the unsigned Windows MSI from the latest GitHub release and run it live.

## Install notes

Ask the user before installing. Not test-run. Screen frames go to the model provider you choose. Full review: reviews.md in the wiki project files.
