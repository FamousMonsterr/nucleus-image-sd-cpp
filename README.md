# Nucleus-Image on stable-diffusion.cpp — reference images (AMD gfx906)

Nucleus-Image (Sparse MoE image DiT, 17B total / ~2B active) is supported by upstream
stable-diffusion.cpp since 2 December 2026: [leejet/stable-diffusion.cpp#2315](https://github.com/leejet/stable-diffusion.cpp/pull/2315).

Use an upstream build and follow its guide:
[docs/models/nucleus_image.md](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/nucleus_image.md).
This repository only keeps reference images and timings.

## Reference images

Produced in November 2026 with a pre-merge revision of the implementation, before the
code was reworked for upstream (it now uses standard classifier-free guidance, among
other changes). Treat them as rough indicators, not as upstream benchmarks.

Hardware: AMD Radeon Pro VII 16 GB (gfx906, Vulkan), Ryzen 5 5600X, 32 GB RAM, Windows 11.

| File | Quant | Prompt | Resolution | Steps | Time | Notes |
|---|---|---|---|---|---|---|
| q5_cabin.png | Q5_1 | "a cozy wooden cabin in a snowy forest at dusk, warm light in the windows, cinematic" | 768×768 | 24 | 27 min (67 s/step) | |
| q8_cabin.png | Q8_0 (experts in system RAM) | same | 768×768 | 24 | 35 min (87 s/step) | |
| q5_apple_success.png | Q5_1 | "a red apple on a wooden table" | 768×768 | 20 | ~3.5 min | |
| q5_lighthouse_cfg1.png | Q5_1 | "a majestic lighthouse on a cliff at sunset" | 512×512 | 20 | ~2 min | cfg=1 (no guidance) |
| q5_lighthouse_cfg4.png | Q5_1 | same | 512×512 | 20 | ~4 min | cfg=4 (renormalized) |
| q8_cat.png | Q8_0 (experts in system RAM) | "a cat sitting on a car in the rain" | 512×512 | 20 | 15 min | |

## Performance summary (gfx906 16 GB, Vulkan, pre-merge revision)

| Quant | VRAM | RAM | Speed |
|---|---|---|---|
| Q5_1 | 12.1 GB | 4.5 GB | 5–11 s/step |
| Q8_0 (experts in system RAM) | ~2 GB | ~16 GB | 45–87 s/step |

On GPUs that cannot hold Q8_0 (18 GB), upstream has `--offload-to-cpu`.

## Credits

- [NucleusAI](https://huggingface.co/NucleusAI/Nucleus-Image) for the model
- [stduhpf](https://huggingface.co/stduhpf/Nucleus-Image-sdcpp) for the Q5_1/Q8_0 quants
- [leejet](https://github.com/leejet/stable-diffusion.cpp) for stable-diffusion.cpp
