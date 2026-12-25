# Feasibility and Constraints

## Hardware Baseline (Minimum Target)

Initial development and Week 1 feasibility testing target an ordinary consumer laptop:
- **GPU:** NVIDIA GTX 1650 (4 GB VRAM)
- **CPU:** AMD Ryzen 5 4600H
- **RAM:** 16 GB

| Model Candidate | Reported Fit in 4 GB VRAM | Week 1 Role |
| --- | --- | --- |
| Qwen3.5 0.8B | Comfortable | Likely browser/WebGPU candidate |
| Qwen3.5 2B | Comfortable | Primary local model to beat |
| Gemma 4 E2B | Tight (conflicting reports; ~40 tok/s reported with offload) | Third test candidate |

## Operational Constraints

- **Run one model at a time:** Load STT, VLM, and TTS sequentially and unload each before starting the next.
- **Check GPU selection in browser:** Laptops with both integrated and discrete GPUs may default WebGPU to the weaker chip.
- **Check `shader-f16` support:** Small, fast web models may require it; provide a fallback format if unavailable.
- **Web limits:** Start with 10 min / 500 MB per video to reduce browser out-of-memory failures.

## Key Open Questions

- Are small local models accurate enough for real videos? (Test first in Week 1!)
- Is Hindi the right second language for the earliest testers?
- What budget is available for paid blind testers, code-signing certificates, and reference cloud AI credit?
- Check trademarks for **Swar** and verify package-name availability (`swar` on npm/PyPI) before publishing packages.
