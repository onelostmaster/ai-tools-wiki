# DroidPod (Android phone as MCP server)

- **Type:** MCP
- **Category:** automation
- **Official URL:** https://github.com/HyunSeob/droidpod
- **GitHub repo:** https://github.com/HyunSeob/droidpod @ 124c34a (main, 2026-12-22 UTC; MIT; APK from GitHub Releases)
- **Price:** Free (MIT, LICENSE in the repo, checked 2026-12-21)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-21

## Safety reason

Code read @124c34a: safe with fixes. Public Funnel, which puts the endpoint on the internet, is the default (android-app/src/me/hyunseob/droidpod/Prefs.java:34; README:145); fix: pick Tailnet Only. Agents with control access can start app updates, on by default (Prefs.java:52-53); fix: Settings > Updates, both off. Control access reads and sends messages (README:140-144); fix: a spare phone with test accounts only.

## Safe install

Safe install (fixes applied):
Only on a spare Android 9+ phone with test accounts. Install the APK from github.com/HyunSeob/droidpod/releases.
In the app: connection mode Tailnet Only; Settings > Updates: daily check off and agent updates off; add banking and mail apps under Home > Protected apps.
Pair with read-only access first; give control access only for a task, then Revoke All.

## YOLO install

YOLO (your own risk): skips Tailnet Only, the update switches and the spare phone.
Install the APK, keep Public Funnel and grant control access.

## Install notes

Ask the user before installing. Not test-run. Needs a Tailscale account (the user already uses Tailscale). Full review: reviews.md in the wiki project files.
