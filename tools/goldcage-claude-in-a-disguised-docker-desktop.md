# GoldCage (Claude in a disguised Docker desktop)

- **Type:** app
- **Category:** agents
- **Official URL:** https://github.com/jidouqie/goldcage
- **GitHub repo:** https://github.com/jidouqie/goldcage @ 8afb9f0 (main, 2026-12-21; PolyForm Noncommercial 1.0.0)
- **Price:** Free for noncommercial use (PolyForm Noncommercial 1.0.0)
- **Decision:** Avoid
- **Safety verdict:** avoid
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @8afb9f0: avoid. README:9,33,37-38: all traffic and DNS through a proxy so the real IP never shows, random hostname, hardware identity and machine-id per install, one PC running several sets each logged in to its own account. That disguises location and identity to Anthropic. No fix: disguise is the product.

## Safe install

Not written yet: use Install notes and the fixes in the Safety reason.

## YOLO install

Not offered.

## Install notes

Do not install: flagged avoid (see Safety reason).
