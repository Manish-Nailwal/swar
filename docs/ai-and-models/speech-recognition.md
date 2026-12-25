# Speech Recognition (STT) Candidates

## Role in Swar

Transcribe existing speech and produce accurate word/segment timestamps so Swar knows **what was already said** and **where quiet gaps occur**.

## Candidate

| Candidate | Runtime | License (from Dec 2026 check) | Status |
| --- | --- | --- | --- |
| Whisper (model size TBD) | Transformers.js (browser & Node.js) | Whisper: MIT · Transformers.js: Apache-2.0 | Unvalidated candidate |

## Evaluation Needs

- Timestamp precision (directly drives speech-overlap metric).
- English and Hindi transcription accuracy on noisy/real-world videos.
- Memory footprint and speed on 4 GB VRAM laptop and WebGPU browsers.
- Behavior on videos with no speech (silent clips, music-only).
