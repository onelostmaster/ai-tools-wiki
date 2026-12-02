# vidbucks (eynalliomer)

- **Type:** plugin
- **Category:** generating videos, editing, video analysis
- **Official URL:** https://github.com/eynalliomer/vidbucks
- **GitHub repo:** https://github.com/eynalliomer/vidbucks @ 3ab86b1 (MIT)
- **Price:** Free on GitHub, MIT (README and curated list, checked 2026-12-01)
- **Decision:** Try
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-01

## Safety reason

Not code-reviewed for safety by the wiki or a review bot; a project read the code at 3ab86b1 for fit (2026-11-30) but its trial run was refused in its sandbox. Verified from the README: a SessionStart hook reports status when Claude Code opens the folder, and its setup skill installs missing tools on your machine step by step.

## Safe install

Unreviewed: contain it: clone at the pinned commit 3ab86b1 into a sandbox folder, leave its SessionStart hook and the setup skill unrun until a review (do not say "set up Vidbucks"), no API keys, and copy only the two reference-analyser scripts if the user OKs that. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask Claude to review it before installing. Claude Code: clone the repo and open Claude Code in the folder; the README's setup skill (/vidbucks-setup or /vidbucks:setup as a plugin) installs the rest.
