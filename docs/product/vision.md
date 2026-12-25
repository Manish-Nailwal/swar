# Product Vision

## Mission

**Give every video a voice.**

Swar is an open-source, local-first AI audio-description tool designed to make visual video content accessible to blind and visually impaired people.

## Core Philosophy

1. **Accessibility first:** Blind and visually impaired users are the primary beneficiaries; screen-reader usability, keyboard control, and clear spoken output guide every design choice.
2. **Local-first AI processing:** Models are intended to run on the user's own device by default so private videos stay private and running costs remain near zero.
3. **Privacy by design:** No mandatory account, no default tracking, and explicit disclosure before any frame leaves the device.
4. **Open-source development:** Transparent source code, documentation, and published accuracy scores.
5. **Human-reviewed AI descriptions:** AI drafts descriptions; a human can inspect, edit, and approve every line before export.
6. **Platform independence:** One shared core powering CLI, web, desktop, and Android over time.
7. **Transparent and measurable quality:** Publish real benchmark results — including failures — on every release.

## Distinction Between Access Formats

| Format | Purpose | Primary Audience |
| --- | --- | --- |
| **Subtitles** | Translate spoken dialogue into text in another language. | Viewers who do not understand the spoken language. |
| **Captions** | Transcribe spoken dialogue plus relevant non-speech sounds (e.g., music, door slams). | Deaf and hard-of-hearing viewers. |
| **Audio description (AD)** | Spoken narration inserted into natural pauses describing key visual information (actions, settings, slides, on-screen text). | Blind and visually impaired viewers. |
| **Extended audio description** | Audio description that temporarily pauses video playback when essential visual information cannot fit in existing gaps. | Blind and visually impaired viewers watching dense content such as lectures. |
| **AI-generated description** | Draft audio description produced by automated vision, speech, and synthesis models, ideally reviewed and edited by a human before release. | Creators, educators, archives, and viewers without access to human describers. |

## Complementing Existing Audio

Swar must **complement**, not repeat, the video's existing soundtrack. If dialogue, sound effects, or narration already convey what is happening, Swar should stay silent or describe only the missing visual context.

## Long-Term Vision

Build a reliable, community-maintained accessibility foundation where:
- Any creator, educator, or archive can draft and review audio descriptions locally at no licensing cost.
- Blind viewers can independently describe personal videos sent to them.
- Indian languages (starting with Hindi, subject to voice quality validation) and additional languages can be added through open adapters.
- Public accuracy reporting pushes open-source audio description forward transparently.
- Over the long term (unresearched and **not** our current focus), explore whether **real-time assistive vision** — from phone cameras to lightweight camera-equipped smart glasses — could be feasible for describing live surroundings, assisting situational awareness, and (only with strict privacy, consent, and safety reviews) optional on-device features such as recognizing consenting known faces. **Our core current focus remains prerecorded video audio description.** See [Future Directions](../roadmap/future-directions.md).

> **Status:** Pre-development. No prototype or working product exists yet.
