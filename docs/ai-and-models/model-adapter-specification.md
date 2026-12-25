# Model Adapter Specification (Conceptual)

This document defines the conceptual contract that future model adapters should satisfy. Final TypeScript types will be designed during implementation.

## Common Adapter Metadata

Every adapter should declare:
- `id` and `displayName`
- `modality`: `stt` | `vlm` | `tts`
- `executionMode`: `local` | `remote`
- `approximateDownloadBytes` (for local models)
- `requiredCapabilities` (e.g., `webgpu`, `shader-f16`, `ollama`)
- `licenseId` and `licenseUrl`
- `supportedLanguages`

## Lifecycle Operations

1. `checkAvailability()` — confirms hardware/runtime readiness without downloading large files.
2. `load(onProgress, abortSignal)` — downloads/initializes model weights with progress updates.
3. `dispose()` — releases GPU/RAM memory so the next pipeline stage can load safely.

## Modality Contracts

- **STT:** Audio buffer + language hint → timestamped transcript segments + detected language.
- **VLM:** Timestamped frame(s) + dialogue context + prior descriptions + writing rules + verbosity mode → draft description text + optional confidence/uncertainty signal.
- **TTS:** Approved text + language + voice ID + target rate → audio buffer + actual duration in seconds.

## Error Taxonomy

`UNSUPPORTED_HARDWARE` · `OUT_OF_MEMORY` · `MODEL_NOT_FOUND` · `DOWNLOAD_FAILED` · `CANCELLED` · `RATE_LIMITED` · `AUTH_FAILED` · `INFERENCE_FAILED`
