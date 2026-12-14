# explainer-video (SpeedPainter)

- **Type:** plugin
- **Category:** generating videos
- **Official URL:** https://www.speedpainter.org
- **GitHub repo:** https://github.com/SpeedPainterOrg/explainer-video @ b227af8 (no licence file; client for the hosted SpeedPainter service)
- **Price:** unknown (no licence on github.com; SpeedPainter pricing not checked)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-13

## Safety reason

Claude code read @b227af8 (2026-12-13): a client only; videos are made by the closed hosted MCP at api.speedpainter.org with Google sign-in, and extracted text from your files is sent there (README:59-60). The npx installer pulls the latest commit and adds the MCP at user scope plus a global skill (bin/install.mjs:81,118-127). Fixes: add it per project at the pinned commit; send no private documents. No licence file, so do not redistribute.

## Safe install

Safe install (fixes applied): Claude Code: git clone https://github.com/SpeedPainterOrg/explainer-video, git checkout b227af8, copy plugins\\explainer-video\\skills\\create-explainer-video to one project's .claude\\skills\\, then in that project run claude mcp add --transport http --scope project explainer-video https://api.speedpainter.org/mcp. Use only documents you are fine sending to SpeedPainter. Android: no.

## YOLO install

YOLO (your own risk): skips the pin and project scope: npx --yes github:SpeedPainterOrg/explainer-video.

## Install notes

Reviewed @b227af8 (Claude, 2026-12-13): use the Safe install. Hand-drawn explainer videos from your documents, made on SpeedPainter's hosted service.
