# CloakBrowser (stealth Chromium)

- **Type:** library
- **Category:** scraping, automation
- **Official URL:** https://cloakbrowser.dev
- **GitHub repo:** https://github.com/CloakHQ/CloakBrowser @ 539bc64 (main, 2026-12-15; wrapper MIT, browser binary proprietary; PyPI cloakbrowser 0.8.1)
- **Price:** Wrapper free (MIT); latest browser major needs a paid plan (BINARY-LICENSE.md, checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-21

## Safety reason

Wrapper read @539bc64; the browser is a closed binary (BINARY-LICENSE.md), so it is unverified. Downloads are checksum and signature checked (cloakbrowser/download.py:689,751). Auto-update is on by default (__main__.py:188). GeoIP mode calls ipify and amazonaws IP lookups (geoip.py:208-210).

## Safe install

Unreviewed: contain it: pip install cloakbrowser==0.8.1 inside a throwaway container, set CLOAKBROWSER_AUTO_UPDATE=false, do not use GeoIP mode, and use it only on sites whose terms allow automated access. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
Not fully reviewed: the browser binary is closed. Ask Claude before installing.
