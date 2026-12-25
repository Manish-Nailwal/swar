# Voice Synthesis (TTS) Candidates

## Role in Swar

Convert approved description text into clear, natural spoken narration for English and (initially targeted) Hindi.

## Shortlisted Candidates (Unvalidated)

| Candidate | Hindi Support | License Note (Requires Verification) | Status |
| --- | --- | --- | --- |
| **Supertonic 3** | Reported yes | Code: MIT · **Model weights: OpenRAIL-M** (adds use restrictions). | Unvalidated; legal review needed. |
| **Kokoro (`kokoro-js`)** | **No Hindi voices in browser package** | Relies on **eSpeak NG (GPL)** — verify redistribution obligations. | Unvalidated; English-only concern for browser. |

## Risks & Policy

- **Ship voices as optional downloads** rather than bundling weights directly in the core repository or app binary.
- Test Hindi voice naturalness and pronunciation with **native Hindi speakers** before promising Hindi in v1.0.
- If a voice license conflicts with Swar's Apache-2.0 distribution or user needs, remove that voice rather than compromising licensing clarity.
- No voice cloning of real individuals is permitted.
