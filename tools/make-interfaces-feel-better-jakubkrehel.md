# make-interfaces-feel-better (jakubkrehel)

- **Type:** skill
- **Category:** design, frontend
- **Official URL:** https://jakub.kr/writing/details-that-make-interfaces-feel-better
- **GitHub repo:** [https://github.com/jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) @ 7e2fab5 (MIT; HEAD on 2026-12-02)
- **Price:** Free (MIT)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

Claude code read @7e2fab5 (2026-12-09): markdown only (SKILL.md plus 5 reference files and agents/openai.yaml); no scripts, hooks, keys or network calls. It tells Claude to reuse the motion library already in package.json and add no new dependency (animations.md:266). Fix: npx skills add fetches the latest commit, so copy the folder at the pinned commit instead.

## Safe install

Safe install (fixes applied): Claude Code (Windows): git clone https://github.com/jakubkrehel/make-interfaces-feel-better, git checkout 7e2fab5, copy skills/make-interfaces-feel-better to one project's .claude\\skills\. Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit: npx skills add jakubkrehel/make-interfaces-feel-better.

## Install notes

Reviewed @7e2fab5 (Claude, 2026-12-09): use the Safe install. UI polish rules (alignment, radius, type, motion, icons) for front-end work; text only.
