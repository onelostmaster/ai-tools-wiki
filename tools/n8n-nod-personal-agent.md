# n8n Nod (personal agent)

- **Type:** app
- **Category:** automation, agents
- **Official URL:** https://nod.n8n.io
- **GitHub repo:** https://github.com/n8n-io/nod @ 52b75f3 (main, 2026-12-15; Apache-2.0; desktop 0.10.17; research preview)
- **Price:** Free (Apache-2.0); needs a ChatGPT plan, an AI key or a local model (README, checked 2026-12-15)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-15

## Safety reason

Code read @52b75f3: safe with fixes. Usage analytics go to n8n's PostHog by default in packaged apps (src/server/analytics.ts:47-50); fix: Settings > Privacy & data > Share usage data off, NOD_ANALYTICS_ENABLED=false, NOD_FEEDBACK_ENABLED=false. The desktop app auto-updates with no off switch (docs install-desktop.mdx:193; desktop/main/main.mjs:2543); fix: self-host the server from a pinned commit.

## Safe install

Safe install (fixes applied):
Preferred, no auto-update: self-host from source at commit 52b75f39a5c4e587be9435bb4a04f15d9cd0ca21 per docs/src/content/docs/deploy (compose.yaml in the repo), with NOD_ANALYTICS_ENABLED=false and NOD_FEEDBACK_ENABLED=false in its environment.
Desktop app (auto-updates every 6 h): in setup leave the email box empty, then Settings > Privacy & data > Share usage data off, and turn Open at login off.
Connect only the accounts a task needs; keep the approval threshold at $5 or lower.

## YOLO install

YOLO (your own risk): skips analytics off, the self-hosted pin and the Open at login change.
Download nod-Setup-x64.exe from https://github.com/n8n-io/nod/releases/latest and run it.

## Install notes

Ask the user before installing. Not test-run; the self-hosted route was read in docs, not tried. Full review: reviews.md in the wiki project files.
