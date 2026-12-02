# Wan2.2 (Wan-Video)

- **Type:** library
- **Category:** generating videos
- **Official URL:** https://github.com/Wan-Video/Wan2.2
- **GitHub repo:** https://github.com/Wan-Video/Wan2.2 @ 1ea34ff (Apache-2.0)
- **Price:** Free, Apache-2.0 (LICENSE.txt, checked 2026-12-01); DashScope prompt extension is a paid Alibaba Cloud API
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @1ea34ff (2026-12-01): safe with fixes. Prompt extension is opt-in (generate.py:170, --use_prompt_extend); the dashscope method sends your prompt to dashscope.aliyuncs.com with DASH_API_KEY (wan/utils/prompt_extend.py:141-151). Weights load with torch.load (wan/modules/t5.py:496, wan/modules/vae2_2.py:883, wan/modules/animate/clip.py:519) and requirements.txt:1 allows torch 2.4, where torch.load unpickles code by default. requirements.txt:15 needs flash_attn. unverified: that TI2V-5B fits in 16 GB of VRAM; containment: test one short clip with --offload_model True --convert_model_dtype --t5_cpu (README.md:229).

## Safe install

Safe install (fixes applied):
Windows (NVIDIA GPU): git clone https://github.com/Wan-Video/Wan2.2, git checkout 1ea34ff, make a venv, install PyTorch 2.6 or newer from pytorch.org (safe weights loading by default), then pip install -r requirements.txt. Download weights only from Wan-AI on Hugging Face (README.md:113), load only LoRAs you trust, and never pass --use_prompt_extend with the dashscope method (use local_qwen or write prompts yourself); don't set DASH_API_KEY. Unverified: whether flash_attn builds on Windows. Android, claude.ai, Claude Code, Hermes: no.

## YOLO install

YOLO (your own risk): skips the commit pin, the torch 2.6 floor and the local-only prompt rule.
git clone, pip install -r requirements.txt, --use_prompt_extend with dashscope and your DASH_API_KEY.

## Install notes

Safe, but ask the user before installing.
Windows with an NVIDIA GPU: pip install -r requirements.txt in a clone (README).
