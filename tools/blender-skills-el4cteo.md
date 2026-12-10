# Blender skills (EL4CTEO)

- **Type:** skill
- **Category:** 3D and games, creative tools
- **Official URL:** https://github.com/EL4CTEO/blender-skills
- **GitHub repo:** https://github.com/EL4CTEO/blender-skills @ e21818b (MIT; v1.4.0 per .claude-plugin/plugin.json; a review bot read f3b63e5 earlier the same day)
- **Price:** Free, MIT (LICENSE, github.com, checked 2026-12-01); Blender is free
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki code read @e21818b (2026-12-01, checking a review bot's read @f3b63e5): safe with fixes. The scripts make no network calls (grep of every .py/.sh/.ps1; the only "curl" hits are a hair-curl parameter, skills/blender-hair-grooming/scripts/groom.py:14,102). By design the agent runs its own Python inside Blender: skills/blender-core/scripts/run_in_blender.py:83-97 starts Blender headless with --factory-startup and the agent's script. install/install.ps1:11 defaults to user scope (~/.claude/skills for every project); -Project DIR switches to project scope (install.ps1:19,25). No hooks, no telemetry, no auto-update.

## Safe install

Safe install (fixes applied):
Windows + Claude Code: install Blender 5.2 LTS or newer from blender.org. git clone https://github.com/EL4CTEO/blender-skills, git checkout e21818b (reviewed), then run install\\install.ps1 -Project <your project folder> so the skills land only in that project's .claude\\skills (install.ps1:19,25), not user-wide. Keep Claude Code permission prompts on so you approve each Blender script run (run_in_blender.py:97); never use --dangerously-skip-permissions. Android, claude.ai, Hermes: no.

## YOLO install

YOLO (your own risk): skips the commit pin, project scope and permission prompts.
Run install\\install.ps1 with no options (user-wide) from the latest main.

## Install notes

Safe, but ask the user before installing.
Windows + Claude Code with Blender 5.2 or newer; install per project with install\\install.ps1 -Project <folder>.
