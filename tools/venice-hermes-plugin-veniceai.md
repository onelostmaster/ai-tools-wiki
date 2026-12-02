# Venice Hermes plugin (veniceai)

- **Type:** plugin
- **Category:** Hermes add-ons, AI
- **Official URL:** https://github.com/veniceai/venice-hermes-plugin
- **GitHub repo:** https://github.com/veniceai/venice-hermes-plugin @ 0315193 (v1.0.0; MIT)
- **Price:** Plugin free (MIT); Venice API usage billed by Venice (price unknown)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @0315193 (2026-12-01): safe with fixes. The key goes only to HTTPS or loopback URLs (src/hermes_provider_venice/__init__.py:107-125) and catalog requests never follow redirects (__init__.py:99); base URL https://api.venice.ai/api/v1 (__init__.py:672). README.md\:105-109\: prompts, tool definitions and tool results go to api.venice.ai; models Venice marks anonymized (Claude, GPT, Gemini) are passed on to the company that serves them; no telemetry, no file reads or writes.

## Safe install

Safe install (fixes applied):
Hermes (Windows): hermes plugins install veniceai/venice-hermes-plugin#src/hermes_provider_venice --ref 0315193c779a2e82059e571d6a513afe53061bea (pinned; README.md:25); use a dedicated Venice key with a spend limit in ~/.hermes/.env; leave VENICE_BASE_URL unset; pick models marked private when prompts should stay with Venice. claude.ai, Claude Code, Android: no.

## YOLO install

YOLO (your own risk): skips the pin and the private-model rule.
Install from the Hermes plugin catalog and use any Venice model.

## Install notes

Safe, but ask the user before installing.
Hermes only (Hermes 0.22.6 or newer per the catalog PR); install pinned with --ref.
