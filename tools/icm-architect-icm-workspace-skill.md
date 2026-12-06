# icm-architect (ICM workspace skill)

- **Type:** skill
- **Category:** agents, documentation, automation
- **Official URL:** https://github.com/RinDig/icm-architect
- **GitHub repo:** https://github.com/RinDig/icm-architect @ 8bc2f56 (main, 2026-10-23; no tags or releases; MIT)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-05)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-05

## Safety reason

Code read @8bc2f56: safe with fixes. Markdown plus 4 standard-library Python scripts; no hooks, no allowed-tools, no network in the scripts. viz.html loads cytoscape and marked from jsDelivr with no integrity hash (scripts/viz.py:143-144) and puts note text into innerHTML unsanitized (viz.py:523-525); fix: delete scripts/viz.py from the copy. Restructure mode removes originals after copying (SKILL.md:90); fix: run it only on a git-tracked folder.

## Safe install

Safe install (fixes applied):
Get a pinned copy: git clone https://github.com/RinDig/icm-architect icm-architect && git -C icm-architect checkout 8bc2f5610d3843b3ffa31a142effe6b6337fef3c, then remove icm-architect/.git and icm-architect/scripts/viz.py (Linux/macOS: rm -rf icm-architect/.git icm-architect/scripts/viz.py; Windows PowerShell: Remove-Item -Recurse -Force icm-architect\.git, icm-architect\\scripts\\viz.py).
Claude Code: move icm-architect/ to ~/.claude/skills/ or a repo's .claude/skills/.
claude.ai: zip the icm-architect folder (folder as zip root) and upload it under Customize > Skills.
Hermes: move it to ~/.hermes/skills/.
Restructure mode only on a folder whose git status is clean, so every removal can be undone.

## YOLO install

YOLO (your own risk): skips the commit pin, the viz.py removal and the git-tracked rule.
git clone https://github.com/RinDig/icm-architect ~/.claude/skills/icm-architect

## Install notes

Ask the user before installing. No tags; pin by commit. Keeping viz.py: add integrity="sha384-J7Q85oZE4GJ/e7+n2aOQsLXfDwwfnA8S2nZAL5BpFsfpCF84zQD7LroZ/dMnLgex" to the cytoscape tag (viz.py:143), integrity="sha384-NNQgBjjuhtXzPmmy4gurS5X7P4uTt1DThyevz4Ua0IVK5+kazYQI1W27JHjbbxQz" to the marked tag (viz.py:144) and crossorigin="anonymous" to both (hashes from the npm tarballs, 2026-12-05), and draw only notes you wrote. SKILL.md is 13 KB (about 3.3k tokens) when it triggers. Paper: https://arxiv.org/abs/2603.16021. Full review: reviews.md in the wiki project files.
