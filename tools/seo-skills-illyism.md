# seo-skills (Illyism)

- **Type:** skill
- **Category:** building a site, research
- **Official URL:** https://github.com/Illyism/seo-skills
- **GitHub repo:** https://github.com/Illyism/seo-skills @ c4b3df6 (MIT; v1.5.0)
- **Price:** Free, MIT (LICENSE.md, checked 2026-12-01); the Ahrefs and DataForSEO skills need those paid accounts
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki code read @c4b3df6 (2026-12-01): safe with fixes. Skills are SKILL.md text; the only script network call is seo/domain-migration/scripts/verify-redirects.sh:12-13 (curl to URLs you give it). README.md:65 points google-search-console at a hosted MCP (https://linkdr.com/mcp), so Search Console data goes to that third party; aiseotracker (README.md:85) and awesome-tools (README.md:97) are third-party services too. README.md:133: no MCP is connected on install. No hooks, no telemetry.

## Safe install

Safe install (fixes applied):
Claude Code (Windows): git clone https://github.com/Illyism/seo-skills, git checkout c4b3df6, and copy only the skill folders you need into your project's .claude/skills (project scope). Add none of the hosted MCP servers (linkdr.com, aiseotracker, awesome-tools). Keep Ahrefs or DataForSEO keys in environment variables, never in the repo. claude.ai, Android, Hermes: no.

## YOLO install

YOLO (your own risk): skips project scope and the no-hosted-MCP rule.
Install it as a plugin user-wide and connect the hosted MCPs from the README.

## Install notes

Safe, but ask the user before installing.
Claude Code: copy the skill folders you need into .claude/skills; skip the hosted MCPs.
