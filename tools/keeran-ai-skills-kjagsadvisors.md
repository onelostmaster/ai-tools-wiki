# keeran.ai skills (kjagsadvisors)

- **Type:** skill
- **Category:** generating videos, editing, social posting
- **Official URL:** https://github.com/kjagsadvisors/keeran.ai
- **GitHub repo:** https://github.com/kjagsadvisors/keeran.ai @ 3135813 (MIT)
- **Price:** Free on GitHub, MIT (github.com, checked 2026-11-18); context.dev is a separate service (price not checked)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2027-01-01

## Safety reason

Claude code read @3135813 (2027-01-01): 7 skills; scripts reach only the site you give, Poly Haven (fetch_assets.py:35) and Google Fonts. Fixes: link-edit/SKILL.md:21 pushes a referral link, so sign up at context.dev yourself; npm install (link-edit/SKILL.md:17) becomes npm ci --ignore-scripts from the lockfiles; bound the unpinned pip installs; hormozi-vsl/README.md:23 needs launch-video, not in this repo, so skip it and window-visualizer.

## Safe install

Safe install (fixes applied): Claude Code on your PC. git clone https://github.com/kjagsadvisors/keeran.ai, git checkout 3135813, copy only the skill folder you need into .claude/skills/. link-edit, reverse-video and match-frame need macOS (Apple Vision, Blender.app); on Windows use hormozi-lead-magnet or rank-your-name. Node parts: npm ci --ignore-scripts in link-edit/fx or match-frame/engine. Python parts: uv pip install --exclude-newer 2026-11-17 <the packages its README names>. context.dev: sign up at context.dev directly and add its MCP with claude mcp add --transport http context https://mcp.context.dev/mcp. rank-your-name: approve every paid OpenSEO call (SKILL.md:32). Skip hormozi-vsl and window-visualizer (they need launch-video, unreviewed).

## YOLO install

YOLO (your own risk): skips the fixes: paste the repo link into Claude Code and let it set up any skill, npm install, unpinned pip, the referral signup, and launch-video from the newsletter.

## Install notes

Reviewed @3135813 (Claude, 2027-01-01): use the Safe install. Seven marketing-video and lead-magnet skills (lead magnet page, VSL, link-edit, match-frame Blender reels, rank-your-name on OpenSEO, reverse-video style copy, window visualizer). Remotion in match-frame has its own company licence terms.
