# Wrangler (Cloudflare CLI)

- **Type:** CLI
- **Category:** developer tools, building a site
- **Official URL:** https://developers.cloudflare.com/workers/wrangler/
- **GitHub repo:** [https://github.com/cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk) @ wrangler 4.172.1 (MIT OR Apache-2.0 on npm; published 2026-12-08)
- **Price:** Free (MIT OR Apache-2.0)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Cloudflare (official npm release; checked by Codex Sol and Claude 2026-12-09): safe at 4.172.1. 4.172.1 is past the ws security update in 4.171.0 that held the old 4.162.0 pin (see the Cloudflare Pages row) and past 4.59.1, the listed v4 fix for CVE-2026-0933.

## Safe install

Safe install (fixes applied):
npm install --save-dev --save-exact wrangler@4.172.1 (inside the worker folder; commit the lockfile)

## YOLO install

YOLO (your own risk): skips the exact pin.
npm install --save-dev wrangler

## Install notes

Project-local dev dependency, not a global install.
