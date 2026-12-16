# skill-distill (teach cheaper models a skill)

- **Type:** skill
- **Category:** agents, Hermes add-ons, developer tools
- **Official URL:** https://github.com/sybil-solutions/skill-distill
- **GitHub repo:** https://github.com/sybil-solutions/skill-distill @ 4c3b307 (main, 2026-11-20; MIT; no tags)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-15)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @4c3b307 (all 14 files): safe with fixes. Students run with approvals off: claude -p --dangerously-skip-permissions (adapters/claude.sh:6), codex --dangerously-bypass-approvals-and-sandbox (adapters/codex.sh:5), omp --auto-approve (adapters/omp.sh:5); fix: run all trials inside a throwaway VM or container with no secrets. Raw session logs stay in git-ignored runs/ (README).

## Safe install

Safe install (fixes applied):
git clone https://github.com/sybil-solutions/skill-distill && git -C skill-distill checkout 4c3b307096aea36ecd6cffddf52d1b415cf63d68
Run the teacher and every student trial inside a throwaway Linux VM or container (Windows: a WSL distro made for it) that holds no API keys except the student's own, no SSH keys and no cloud logins; delete it after the run.
Inside it, Claude Code: link skill-distill/skills/skill-distill to ~/.claude/skills/skill-distill. Needs tmux, git, Python 3.10+.

## YOLO install

YOLO (your own risk): skips the commit pin and the throwaway VM.
git clone https://github.com/sybil-solutions/skill-distill && ln -s "$PWD/skill-distill/skills/skill-distill" ~/.claude/skills/skill-distill

## Install notes

Ask the user before installing. Not test-run. Optional web capture needs pip install playwright pillow (README). Full review: reviews.md in the wiki project files.
