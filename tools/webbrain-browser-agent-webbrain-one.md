# WebBrain browser agent (webbrain-one)

- **Type:** app
- **Category:** agents, automation
- **Official URL:** https://webbrain.one
- **GitHub repo:** https://github.com/webbrain-one/webbrain @ c40d107 (GPL-3.0 from 33.0.0; extension 49.3.0 per src/chrome/manifest.json)
- **Price:** Free, GPL-3.0 (LICENSE, checked 2026-12-01); model cost depends on the provider you pick
- **Decision:** Skip
- **Safety verdict:** caution
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @c40d107 (2026-12-01, checking a review bot's read): caution. src/chrome/manifest.json asks for <all_urls> and http://*/* plus debugger, cookies, webRequest, clipboardRead, tabCapture, downloads and privateNetworkAccess. The extension wires captcha-solving services (src/chrome/src/agent/captcha-provider-config.js, src/chrome/src/ui/captcha-settings.js). No analytics library (grep of src/chrome for posthog, sentry, mixpanel, amplitude, google-analytics). Fixed in Safe install: separate profile with no logins, captcha solvers off, local model. No fix: any page the agent reads can carry injected instructions, and with debugger, cookies and all-sites access it acts on them; no setting narrows those permissions.

## Safe install

Safe install (fixes applied):
Windows: make a separate Chrome or Edge profile with no saved logins, passwords or synced accounts; install WebBrain only from the official store link in the README (version 49.3.0 matches the reviewed commit c40d107); leave every captcha-solver key empty; use a local model (LM Studio or Ollama, per README) or a provider key with a spend limit; never open banking, email or work sites in that profile. Android, claude.ai, Claude Code, Hermes: no.

## YOLO install

YOLO (your own risk): skips the separate profile, captcha solvers off and the local model.
Install from the store in your main browser profile with any provider key.

## Install notes

Caution: read the Safety reason and ask the user before installing.
Windows browser extension (Chrome, Edge and Firefox store links in the README); use only in a separate profile with no logins.
