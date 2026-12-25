# User Journeys

These conceptual journeys define the intended experience once Swar is built.

## 1. Blind Viewer (Web / Future Android)
1. Opens Swar in a browser (or shares a file on Android later) with a screen reader active.
2. Selects a local video received from a friend or colleague.
3. Reviews the model download size notice and consents once (if not cached).
4. Chooses language (English or Hindi) and detail level (concise or detailed).
5. Monitors processing progress announced via ARIA live regions.
6. Plays back the described video, optionally edits or flags a line, and downloads outputs.

## 2. Educator or Course Team (Web / Desktop / CLI)
1. Selects one lecture video (or a folder in CLI/Desktop).
2. Enables **extended descriptions** because lectures rarely leave quiet gaps.
3. Exports a draft (`.swar.json` or editor session) showing flagged uncertain descriptions (e.g., complex diagrams or formulas).
4. Corrects slide text or terminology and approves the final script.
5. Exports described video, WebVTT, separate AD track, and transcript for the course platform.

## 3. Video Creator (Web / Desktop)
1. Loads an edited master video before publishing.
2. Chooses concise mode so descriptions stay unobtrusive.
3. Uses the timestamp-synced editor to tighten phrasing and verify audio ducking.
4. Downloads the described video or separate AD track to publish alongside the original.

## 4. Developer or Archivist (CLI)
1. Runs a single command on a video or folder (`swar folder/ --extended`).
2. Reviews generated draft JSON files for quality and flags.
3. Runs the render step after optional edits.
4. Incorporates batch outputs into an archive pipeline.

## Future Vision & Exploratory Use Case (Unresearched — Not Current Focus)

### 5. Real-Time Everyday Vision via Camera or Smart Glasses
> *Future vision only — not yet researched or validated for feasibility, and not part of v1.0 or near-term milestones. **Our core current focus remains audio description for prerecorded video files.** See [Future Directions](../roadmap/future-directions.md).*

1. A blind or visually impaired user wears lightweight camera-equipped glasses (or uses a phone camera) running a future low-latency, local-first Swar model.
2. Swar describes live surroundings concisely — objects, doorways, text, signs, and room layout — directly in audio.
3. In the long term, with rigorous safety validation, it aims to assist situational awareness and navigation alongside primary mobility aids (white cane / guide dog).
4. Only with explicit opt-in, on-device-only storage, consent, and legal/privacy review could a future version notify the user when a consenting known person is nearby.
