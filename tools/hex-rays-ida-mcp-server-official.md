# Hex-Rays IDA MCP Server (official)

- **Type:** MCP
- **Category:** security, developer tools
- **Official URL:** https://docs.hex-rays.com/add-ons/mcp
- **GitHub repo:** [https://github.com/HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) @ 70c62ef (MIT; release v20261207.0.1, 2026-12-07). Not the same as mrexodia/ida-pro-mcp (separate row ida-pro-mcp).
- **Price:** Free (MIT); needs a paid IDA license, 9.4 or later
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-09

## Safety reason

Hex-Rays (official vendor product; announcement [hex-rays.com/blog/hex-rays-ida-mcp-server](http://hex-rays.com/blog/hex-rays-ida-mcp-server) links this repo; checked by Claude and Codex 2026-12-09): safe. First-party MCP server that lets agents read and act on IDA databases alongside you. Needs a licensed IDA 9.4 or later with idalib. Its installer ida-hcli is pinned in Safe install.

## Safe install

Safe install (fixes applied):
Windows / Claude Code: uvx ida-hcli@0.29.2 mcp install (the official Hex-Rays installer, pinned to its PyPI release of 2026-12-08; [docs.hex-rays.com/add-ons/mcp](http://docs.hex-rays.com/add-ons/mcp)). Needs a licensed IDA 9.4 or later with idalib. Official vendor product; nothing else to fix.

## YOLO install

YOLO (your own risk): skips the installer version pin.
uvx ida-hcli mcp install

## Install notes

Windows / Claude Code: uvx ida-hcli mcp install ([docs.hex-rays.com/add-ons/mcp](http://docs.hex-rays.com/add-ons/mcp)). Needs a licensed IDA 9.4 or later with idalib. Walkthrough: [docs.hex-rays.com/add-ons/mcp/getting-started](http://docs.hex-rays.com/add-ons/mcp/getting-started).
