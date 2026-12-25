# Web Platform (Phase 2)

- **Hosting candidate:** Cloudflare Pages (static site, zero server-side inference).
- **Status:** Planned (unbuilt).
- **Purpose:** Accessible, zero-install browser experience where videos remain on the user's device.

## Intended Five-Step Workflow

1. Choose a local video file.
2. Pick language and level of detail (concise or detailed).
3. Monitor processing progress announced to screen readers.
4. Listen to playback and edit any description line.
5. Download outputs (described video, AD track, WebVTT, transcript).

## Key Constraints

- **Initial download size:** First visit may download several hundred MB of model files. Always display size and request explicit consent first.
- **WebGPU & `shader-f16`:** Fast browser-local inference depends on WebGPU; check which GPU the browser uses (integrated vs discrete). Fall back to a smaller model, BYO AI key, or CLI when unsupported.
- **Initial file limits (proposed):** Start with **10 minutes and 500 MB** per video on the web to prevent browser out-of-memory crashes.

## Acceptance Criteria

A blind tester completes all five steps using a screen reader with no external assistance, and at least 20 people try the beta.
