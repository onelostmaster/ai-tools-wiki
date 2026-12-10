# muse-tan X reader (nyanshiba)

- **Type:** CLI
- **Category:** scraping, research
- **Official URL:** https://github.com/nyanshiba/muse-tan
- **GitHub repo:** https://github.com/nyanshiba/muse-tan @ d933b69 (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-02)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki code read @d933b69 (2026-12-02): safe with fixes. x_thread.py (workspace/custom-connectors/custom.x_thread/bin/) uses only the Python standard library (lines 34-45) and reads cdn.syndication.twimg.com (line 51), an unofficial endpoint X can change or block. --direct-network (x_thread.py:999-1001) bypasses any proxy and resolves names over DNS-over-HTTPS. X_THREAD_DEBUG=1 writes logs to /tmp (x_thread.py:29-30). No shell=True, eval or exec in the repo. The rest of the repo is Muse-only: an Instagram embed scraper (README Notices says Instagram terms forbid it) and a mail-watcher hook polling every 300 s (custom-skills/muse_mail_watcher/SKILL.md:23).

## Safe install

Safe install (fixes applied):
Windows + Claude Code: download only workspace/custom-connectors/custom.x_thread/bin/x_thread.py at commit d933b69 and run it with Python for single public posts; never pass --direct-network; leave X_THREAD_DEBUG unset; no polling or bulk crawling (README Notices). Skip the Instagram and mail-watcher parts. Android, claude.ai, Hermes: no.

## YOLO install

YOLO (your own risk): skips the single-file copy, the proxy rule and the no-polling rule.
Clone the whole repo at HEAD and use every skill, with --direct-network.

## Install notes

Safe, but ask the user before installing.
Single Python file (x_thread.py) for Claude Code on Windows; the connector itself is for Meta Muse.
