# OpenCodeReview (Alibaba)

- **Type:** CLI
- **Category:** coding, developer tools, security
- **Official URL:** https://open-codereview.ai
- **GitHub repo:** https://github.com/alibaba/open-code-review @ af97d1e (Apache-2.0)
- **Price:** Free, Apache-2.0 (LICENSE, checked 2026-12-01); model tokens are yours
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @af97d1e (2026-12-01): safe with fixes. Telemetry is off unless OCR_ENABLE_TELEMETRY=1 (internal/telemetry/config.go:35,47) and the OTLP endpoint is empty by default (config.go:17). install.ps1:2 is an irm | iex one-liner; the script does check sha256sum.txt. README.md:159: ocr review uses OCR's own provider keys; /open-code-review:delegate-review uses Claude Code's own model (README.md:160).

## Safe install

Safe install (fixes applied):
Windows: download the release zip and sha256sum.txt from github.com/alibaba/open-code-review/releases by hand, compare with Get-FileHash, and put ocr.exe in a folder you choose (not irm | iex). Never set OCR_ENABLE_TELEMETRY or OCR_CONTENT_LOGGING. Claude Code: install the plugin from plugins/open-code-review/claude-code at af97d1e and use /open-code-review:delegate-review, so no extra API key is needed; keep permission prompts on. Android, claude.ai, Hermes: no.

## YOLO install

YOLO (your own risk): skips the hand checksum check and the delegate-only rule.
irm https://open-codereview.ai/install.ps1 | iex (install.ps1:2), then ocr review with your own provider key.

## Install notes

Safe, but ask the user before installing.
Windows CLI from GitHub Releases; Claude Code plugin in plugins/open-code-review/claude-code.
