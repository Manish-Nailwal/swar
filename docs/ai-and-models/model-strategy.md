# Model Strategy

Swar relies on three existing classes of open models:
1. **Speech recognition (STT)** — transcribe dialogue and capture timestamps.
2. **Vision-language model (VLM)** — interpret keyframes and draft visual descriptions.
3. **Voice synthesis (TTS)** — speak approved descriptions into quiet gaps.

All models listed in this repository are **unvalidated research candidates**, not final selections.

## Core Principles

- **Adapter isolation:** Every model sits behind a replaceable adapter interface so newer small models can be adopted cleanly.
- **Sequential loading:** On 4 GB VRAM laptops (minimum target hardware), load one model at a time and unload it before starting the next.
- **Optional downloads:** Especially for voices and large VLMs, download only after displaying size and license details.
- **Local default, cloud opt-in:** Support bring-your-own AI API keys for users whose hardware cannot run local VLMs adequately.
- **Test before building:** Evaluate candidate models on 10 MTG-AD clips in Week 1 before committing to full implementation.
