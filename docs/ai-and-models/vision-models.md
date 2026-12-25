# Vision Models (VLM) Candidates

> **Biggest technical unknown:** Whether a model small enough for an ordinary laptop or browser describes video accurately enough without excessive hallucinations.

## Shortlisted Candidates (Unvalidated)

| Model | Reported Download | Target Platform | License (verify per weights) | Notes |
| --- | --- | --- | --- | --- |
| SmolVLM 256M | ~170 MB | Browser | Verify before use | Fast, reported as visibly weaker on complex scenes. |
| Qwen3.5 0.8B | ~500 MB | Browser | Apache-2.0 (verify weights) | Likely balance for WebGPU browser execution; fits 4 GB VRAM comfortably (reported). |
| Qwen3-VL 2B | ~1.2 GB | Browser | Apache-2.0 (verify weights) | Higher quality expected, slower first download. |
| Qwen3.5 2B | 2.7 – 3.1 GB | CLI / Desktop (Ollama) | Apache-2.0 (verify weights) | Primary local baseline candidate to beat in Week 1. |
| Gemma 4 E2B | ~2.58 GB | Desktop / Android (LiteRT-LM) | Verify exact terms | Tight on 4 GB VRAM (conflicting reports); has a mobile-oriented variant. |

## Hardware Notes

- Minimum test baseline: **GTX 1650 (4 GB VRAM), Ryzen 5 4600H, 16 GB RAM**.
- Browser checks must detect whether WebGPU selects a discrete or integrated GPU and whether `shader-f16` is available.
- Keep model names and quantization formats configurable; do not hard-code any single candidate into the core pipeline.
