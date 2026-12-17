# Amazon Ergo (open-weights model)

- **Type:** API
- **Category:** AI, coding
- **Official URL:** https://www.aboutamazon.com/amazon-ergo
- **GitHub repo:** unknown (no code repo; weights on Hugging Face as Amazon-FMR/Ergo per a review bot)
- **Price:** Bedrock: $1 per million input tokens, $0.03 cached input, $3 output (aboutamazon.com/amazon-ergo, checked 2026-12-01); weights free under the Amazon Ergo Open-Weights License
- **Decision:** Skip
- **Safety verdict:** unreviewed
- **Safety basis:** Inferred (unreviewed)
- **Last checked:** 2026-12-01

## Safety reason

Not reviewed: open weights with no code to read. Official page (aboutamazon.com, 2026-12-01): 1.1T total and 55B active parameters, so it will not run on a 16 GB GPU; Bedrock serves it with zero data retention. Benchmarks are Amazon's own runs. unverified: how Claude Code connects to it (the page says it works with Claude Code but gives no steps).

## Safe install

Unreviewed: contain it: use it only through Amazon Bedrock with a dedicated AWS key that has a budget alarm, keep it on private hobby repos, never paste secrets into prompts. Get a review of the connection method before real use.

## YOLO install

Not offered.

## Install notes

Not code-reviewed yet: ask a review bot or Claude to review it before installing. Amazon Bedrock API, or open weights for large GPU servers; no setup steps on the official page.
