# remocn (Remotion components)

- **Type:** library
- **Category:** generating videos, frontend
- **Official URL:** https://remocn.dev
- **GitHub repo:** https://github.com/remocn/remocn @ 1765865 (MIT)
- **Price:** Free, MIT (LICENSE, checked 2026-12-01)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-09

## Safety reason

Not code-reviewed for safety. Verified @1765865: components install with npx shadcn@latest add @remocn/<name>, which fetches JSON from remocn.dev/r/<name>.json (remocn.dev docs), so you get what the site serves at that moment, not a pinned commit; server.json describes a hosted Remotion MCP at remocn.dev; the repo's own package.json postinstall (fumadocs-mdx) only runs if you build the site.

## Safe install

Unreviewed: contain it: copy one component's source from the GitHub repo at 1765865 into a sandbox Remotion project instead of using the shadcn CLI, read it before use, skip the hosted MCP, no API keys. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing. Remotion projects: npx shadcn@latest add @remocn/<name> (remocn.dev docs).
