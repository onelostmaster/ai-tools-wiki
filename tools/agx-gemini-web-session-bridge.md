# agx (Gemini web session bridge)

- **Type:** MCP
- **Category:** developer tools
- **Official URL:** https://github.com/xsser/agx
- **GitHub repo:** https://github.com/xsser/agx @ 51f8b9a (main, 2026-12-17; MIT)
- **Price:** Free (MIT)
- **Decision:** Avoid
- **Safety verdict:** avoid
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @51f8b9a: avoid. It copies Google session cookies __Secure-1PSID and __Secure-1PSIDTS from Chrome (src/chrome_cookie.py:8,39-41) to drive the Gemini web app as an unofficial API (README:4-5). That is using a consumer Google sign-in through a third-party tool, which our Google AI Pro rule forbids. No fix: cookie reuse is how it works.

## Safe install

Not written yet: use Install notes and the fixes in the Safety reason.

## YOLO install

Not offered.

## Install notes

Do not install: flagged avoid (see Safety reason).
