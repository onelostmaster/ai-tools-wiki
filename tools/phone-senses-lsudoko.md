# Phone Senses (LSUDOKO)

- **Type:** plugin
- **Category:** Hermes add-ons, messaging
- **Official URL:** https://github.com/LSUDOKO/Phone-Senses
- **GitHub repo:** https://github.com/LSUDOKO/Phone-Senses @ 452b158 (MIT; plugin 0.2.0)
- **Price:** Free, MIT (LICENSE, checked 2026-12-01)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-09

## Safety reason

the wiki code read @452b158 (2026-12-01): safe with fixes. The phone helper runs fixed termux-* argv with shell=False and a timeout (phone_helper/commands.py:53-60); no shell=True in the repo. It listens on 127.0.0.1 by default (phone_helper/helper.py:383); --host 0.0.0.0 serves your whole Wi-Fi (helper.py:7,369). The Hermes plugin registers pre_tool_call, post_tool_call and transform_tool_result hooks (plugin/__init__.py:73-75), so it sees every Hermes tool call and masks one-time codes in other tools' results. allow_otp_reveal defaults to false (plugin/plugin.yaml:58-60). No telemetry code.

## Safe install

Safe install (fixes applied):
Android (Termux + Termux:API from F-Droid): pkg install openssl first, then git clone https://github.com/LSUDOKO/Phone-Senses and git checkout 452b1587ec2c43c7671f733bffdd5e43680a92c0; run the helper on the default 127.0.0.1 or your phone's Tailscale IP, never 0.0.0.0 on shared Wi-Fi. Hermes (Windows): install the plugin pinned to the same commit; keep allow_otp_reveal off and never answer "always" to SMS-send prompts; keep the pairing token out of chats and pages. Skip backend/ and android/. claude.ai, Claude Code: no.

## YOLO install

YOLO (your own risk): skips the commit pin, loopback binding and OTP reveal off.
hermes plugins install phone-senses, and run the helper with --host 0.0.0.0.

## Install notes

Safe, but ask the user before installing.
Android with Termux + Termux:API (F-Droid) plus the Hermes plugin (hermes plugins install phone-senses, per the X post).
