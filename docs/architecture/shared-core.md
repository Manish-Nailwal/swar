# Shared Core

The shared core is the heart of Swar. It contains the platform-independent logic that turns raw speech timestamps and visual observations into well-timed, reviewable audio descriptions.

## Planned Modules (Conceptual)

- **Project schema:** Portable JSON representation of a video's metadata, dialogue transcript, quiet gaps, keyframes, draft/approved description lines, uncertainty flags, and pause markers.
- **Gap finder:** Merges speech timestamps (and future non-speech audio cues) into usable quiet intervals with configurable padding margins.
- **Prompt builder:** Assembles DCMP-aligned writing rules, concise/detailed mode instructions, nearby dialogue, prior descriptions, and language targets.
- **Duration estimator:** Estimates spoken duration per language and voice rate before TTS synthesis.
- **Gap fitter:** Selects, trims, or flags descriptions to respect the target pace (~3 words per quiet second, pending validation) and inserts extended-AD pause cues when needed.
- **Format exporters:** Serializes approved scripts into WebVTT and plain-text transcripts.

## Core Design Invariants

1. **Zero UI or OS coupling:** Runs identically inside Node.js (CLI), browsers (Web/Desktop), and future mobile wrappers.
2. **Deterministic outputs given identical inputs:** Makes benchmarking and regression testing reproducible.
3. **Human edits are first-class:** Re-timing or re-rendering preserves user modifications.
4. **No silent network calls:** Core never contacts an external API unless invoked through an explicitly opted-in adapter.
