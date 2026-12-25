# Desktop Platform (Phase 3)

- **Wrapper candidate:** Tauri (reusing the accessible web UI).
- **Target order:** Windows first, then macOS and Linux.
- **Status:** Planned (deferred until Web beta & v1.0 gates pass).

## Intended Capabilities

- Long-video processing (e.g., 2-hour lecture recordings).
- Whole-folder batch queues.
- Access to larger local models (e.g., via Ollama or bundled runtime adapter) without browser memory limits.
- Fully offline workflows once models are downloaded.

## Key Constraints

- **Code signing:** Unsigned installers trigger OS security warnings; signing certificates cost money and must be planned before broad public distribution.
- **FFmpeg bundling vs user install:** Verify licensing implications (LGPL/GPL depending on build flags) before bundling FFmpeg.

## Acceptance Criteria

A 2-hour video completes on an ordinary laptop without crashing, and web/CLI reach at least 100 monthly active users before starting full desktop investment.
