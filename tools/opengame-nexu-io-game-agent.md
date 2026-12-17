# OpenGame (nexu-io game agent)

- **Type:** app
- **Category:** 3D and games
- **Official URL:** https://github.com/nexu-io/opengame
- **GitHub repo:** https://github.com/nexu-io/opengame @ 08f79b1 (main, 2026-12-15; Apache-2.0)
- **Price:** Free (Apache-2.0); hosted OpenDesign Cloud priced on its site (not checked)
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-15

## Safety reason

Not reviewed: 22,684 files at @08f79b1. Seen in a quick grep: a PostHog tracking module (tracking/, tracking/posthog-geoip.hog) with no off switch found, install.sh downloads a package with curl (install.sh:28), README sends users to the hosted OpenDesign Cloud. unverified: what tracking sends and how to turn it off.

## Safe install

Unreviewed: contain it: run it only in a throwaway VM with no personal accounts and only a capped test API key, watch its network, and skip OpenDesign Cloud. Get a review before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing.
