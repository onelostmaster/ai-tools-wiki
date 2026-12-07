# cartoon-skill (artemiimillier)

- **Type:** skill
- **Category:** generating videos
- **Official URL:** https://github.com/artemiimillier/cartoon-skill
- **GitHub repo:** https://github.com/artemiimillier/cartoon-skill @ e92360c (MIT)
- **Price:** Skill free on GitHub, MIT (LICENSE file, checked 2026-11-21); Viralex AI price unknown
- **Decision:** Skip
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

Claude code read @e92360c (2026-12-05). No fix: SKILL.md:15 and kit/scripts/onboarding.py:52,92 block all work until the closed, hosted Viralex AI MCP (the author's own service, README.md:41,114) is connected; it receives your niche and reference links and has no code to read. Rest checked: keys stay in gitignored cartoon/.env (scripts/_common.py:11-19); make_character.py sends your photo to OpenAI or Gemini (lines 57, 71).

## Safe install

Safe install (fixes applied): only if you accept the Viralex gate: separate Windows project folder, git clone https://github.com/artemiimillier/cartoon-skill, git checkout e92360c, copy .claude/skills/cartoon into that project's .claude\\skills\\ only; spend-capped keys in cartoon/.env; skip make_character.py (uploads your photo) and send_telegram.py; keep Claude Code's permission prompts on. Android: no.

## YOLO install

YOLO (your own risk): skips the separate project, key caps and script skips: copy the skill into %USERPROFILE%\.claude\\skills\\ and follow the README setup.

## Install notes

Caution: read the Safety reason and ask the user before installing.
Reviewed @e92360c (Claude, 2026-12-05): caution, because setup is gated on the third-party Viralex AI MCP. cartoon-shorts-skill (safe, no hosted gate) does the same job.
