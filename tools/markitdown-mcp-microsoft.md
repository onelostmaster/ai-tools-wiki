# MarkItDown MCP (Microsoft)

- **Type:** MCP
- **Category:** research, Notion and productivity
- **Official URL:** https://pypi.org/project/markitdown-mcp/
- **GitHub repo:** https://github.com/microsoft/markitdown @ 9464516 (2026-12-02; packages/markitdown-mcp 0.0.1a8; MIT)
- **Price:** Free (MIT, PyPI, checked 2026-12-02)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-02

## Safety reason

Code read @9464516 (2026-12-02): safe with fixes. convert_to_markdown takes file: URIs, so it reads any file the server can reach (packages/markitdown-mcp/src/markitdown_mcp/__main__.py:21); fix: run it in Docker with only one folder mounted read-only. HTTP mode must stay on 127.0.0.1 (README.md:4); fix: use stdio. Plugins off by default (MARKITDOWN_ENABLE_PLUGINS, __main__.py:51); keep it unset.

## Safe install

Safe install (fixes applied):
Claude Code / Windows: build the image from the pinned commit: git clone https://github.com/microsoft/markitdown && git -C markitdown checkout 946451657e8d93bb1fa6dacea90cae47e6a083d3 && docker build -t markitdown-mcp:0.0.1a8 markitdown/packages/markitdown-mcp; then claude mcp add markitdown -- docker run --rm -i --network none -v "<folder>:/workdir:ro" markitdown-mcp:0.0.1a8 (add network back only for http: URIs).
Hermes: same docker command in config.yaml mcp_servers.

## YOLO install

YOLO (your own risk): skips Docker, the read-only mount and the pin.
pip install markitdown-mcp && claude mcp add markitdown -- markitdown-mcp

## Install notes

Ask the user before installing. Docker needed for the safe path. Alpha version (0.0.1a8).
