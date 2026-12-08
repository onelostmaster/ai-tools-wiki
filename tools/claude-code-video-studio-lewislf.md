# claude-code-video-studio (lewislf)

- **Type:** skill
- **Category:** generating videos, voice and audio
- **Official URL:** https://github.com/lewislf/claude-code-video-studio
- **GitHub repo:** https://github.com/lewislf/claude-code-video-studio @ 07ec7f7 (MIT)
- **Price:** Free, MIT (github.com, checked 2026-11-14)
- **Decision:** Skip
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-07

## Safety reason

Claude code read @07ec7f7 (2026-12-07): no hooks or keys; README.md:162-170 lists every download. The skills run npx hyperframes@0.8.185 (studio/scenes.py:16,48), which sends telemetry unless switched off; fix: npx hyperframes@0.8.185 telemetry disable first. Models download from Hugging Face (studio/tts.py:60, music.py:21); MusicGen weights are non-commercial (README.md:176). Needs Linux with an NVIDIA GPU (systemd-run, CUDA).

## Safe install

Safe install (fixes applied): Linux or WSL2 with an NVIDIA GPU, Python venv, ffmpeg, Node: git clone https://github.com/lewislf/claude-code-video-studio, git checkout 07ec7f7, add the folder as a Claude Code plugin from that clone; run npx hyperframes@0.8.185 telemetry disable once before the first video. Use your own licensed music on monetized videos (MusicGen is CC-BY-NC). Android: no.

## YOLO install

YOLO (your own risk): skips the pinned commit and the telemetry switch-off: install the plugin from main and let HyperFrames run with its defaults.

## Install notes

Reviewed @07ec7f7 (Claude, 2026-12-07): use the Safe install. Local GPU studio: script to narrated video with OmniVoice voices, MusicGen music and HyperFrames scenes.
