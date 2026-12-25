# System Design

This document outlines the proposed logical layers and component responsibilities for Swar. It does **not** define final code structure or approved libraries.

## Logical Components

| Layer | Responsibilities | Must NOT Own |
| --- | --- | --- |
| **Shared Core** | Quiet-gap detection, scene selection policies, prompt construction, duration estimation, gap fitting, extended-AD timing, project JSON schema, WebVTT/transcript exporters. | Direct DOM APIs, CLI flags, OS filesystem calls, vendor-specific model SDKs. |
| **Media Adapter** | Video metadata reading, audio extraction, scene-change signals, frame sampling, audio mixing/ducking, final video encoding. | Description prompting, UI state, cloud API keys. |
| **AI Model Adapters** | Executing STT, VLM, and TTS inference against local runtimes or opt-in external APIs; returning structured outputs and confidence/error metadata. | Gap-fitting policy, final export formatting, silent uploads. |
| **Accessible UI** | Video player, synchronized editable transcript/AD timeline, keyboard shortcuts, ARIA live status announcements, model download consent UI. | Direct inference algorithms or hidden state persistence. |
| **Platform Shells** | CLI argument parsing & batch queues; Web static hosting & WebGPU detection; Desktop Tauri wrapper & offline folder access; Android share-intent integration. | Duplicated timing or prompting logic. |

## Proposed Repository Layout (Future Implementation Only)

*Do not create these directories until the documentation and feasibility phases are approved.*

```text
swar/
  packages/
    core/       gap finding, prompts, fitting, timing, file formats
    models/     adapters: browser, Ollama, user's own API key
    voices/     adapters for each voice
    ui/         accessible editor and player
  apps/
    web/        static site for Cloudflare Pages
    cli/        swar command
    desktop/    Tauri wrapper
    android/    added last
  bench/        accuracy tests and published results
  docs/
```

## Key Failure-Isolation Rules

- A model timeout or out-of-memory error should fail gracefully with an actionable message and preserve any completed draft lines.
- Long-running stages should support cancellation and checkpointed draft JSON outputs so users do not lose editing work.
- Missing WebGPU or insufficient VRAM must degrade to a clear fallback recommendation (smaller model, BYO API key, or CLI).
