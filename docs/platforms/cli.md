# CLI Platform (Phase 1)

- **Target OS:** Windows, macOS, Linux.
- **Status:** Planned (unbuilt).
- **Purpose:** Fastest way to validate AI description quality, timing logic, and batch archive workflows.

## Intended Command Design (Illustrative Only)

```bash
npx swar lecture.mp4                      # described video, English
npx swar lecture.mp4 --lang hi            # Hindi
npx swar lecture.mp4 --draft              # draft text/JSON only for checking
npx swar render lecture.swar.json         # build described video after editing
npx swar folder/ --extended               # batch processing, pausing where needed
```

## Capabilities

- Single-video processing and batch folder processing.
- Draft-then-render workflow so descriptions can be reviewed and edited before TTS mixing.
- Export described video, separate AD track, WebVTT, and transcript.
- Uses user-installed FFmpeg (candidate) and local models (e.g., Ollama / Transformers.js candidates).

## Constraints

- Requires clear setup instructions and graceful checks when FFmpeg or a local model runtime is missing.
- Must run sequentially (one model loaded at a time) on modest hardware (4 GB VRAM baseline).

## Acceptance Criteria

A new user on Windows, macOS, or Linux can describe a 5-minute video using only the README, and 3 blind testers confirm descriptions help on at least 7 of 10 test videos.
