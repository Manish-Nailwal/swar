# Android Platform (Phase 4)

- **Distribution plan:** GitHub Releases and F-Droid first (Google Play requires a registration fee).
- **Status:** Planned (deferred until Desktop is stable).

## Primary Use Case

Share a video directly from another app into Swar ("share-to-Swar") and hear an audio-described version on the phone.

## Technical Candidate & Constraints

- On-device inference candidate: **Gemma 4 E2B via Google LiteRT-LM** (~2.58 GB download).
- One community guide indicates ~8 GB RAM may be required (unverified on real target phones).
- Older or lower-memory phones will need a fallback (user's own AI key or an optional future paid service).
- Battery, thermal throttling, and processing latency must be tested on real mid-range devices.

## Acceptance Criteria

Desktop is stable, and a 1-minute video clip is described on at least two mid-range Android phones within a time window testers accept.
