# Swar

> **Give every video a voice.**

An open-source, local-first AI audio-description tool designed to make video content more accessible to blind and visually impaired people.

**Project status:** `Pre-development / Documentation and architecture preparation`

No functional application, package, or downloadable release exists yet. This repository currently contains the product specification, architecture proposals, accessibility and evaluation standards, governance, and roadmap ahead of technical feasibility validation and implementation.

- **Website:** [getswar.com](https://getswar.com) · [getswar.in](https://getswar.in)
- **Repository:** [github.com/Manish-Nailwal/swar](https://github.com/Manish-Nailwal/swar)
- **License:** [Apache-2.0](LICENSE) (proposed for project code; AI models and voices have separate licenses)

---

## What is Swar?

Swar analyzes local video files, identifies visual information that is not already communicated by the soundtrack, drafts concise audio descriptions, fits them into quiet gaps, and produces synchronized spoken descriptions alongside editable text exports.

A person always has the option to review, edit, and approve descriptions before final export.

### Core Philosophy

- **Accessibility first:** Designed with and for blind and visually impaired users, with screen-reader and keyboard access treated as core requirements.
- **Local-first AI processing:** Models are intended to run on the user's own device by default so private videos do not need to leave it.
- **Privacy by design:** No mandatory account and no default tracking in the planned free experience.
- **Open-source development:** Transparent code, documentation, and published evaluation scores.
- **Human-reviewed AI descriptions:** AI drafts; humans verify and correct.
- **Platform independence:** One shared processing core wrapped across CLI, web, desktop, and Android.
- **Transparent quality:** Publish both successful and unsuccessful benchmark results.

## The Accessibility Problem

Captions made video more usable for deaf and hard-of-hearing viewers. Blind and visually impaired viewers still face a major gap: visual actions, slides, demonstrations, and on-screen text often go unspoken.

- Approximately 43 million people were blind in 2020, and 295 million more had moderate to severe vision loss (see [Research References](docs/research/references.md)).
- Under the ADA Title II web rule, US public entities serving 50,000 or more people must meet WCAG 2.1 AA by 26 April 2027 (smaller entities by 26 April 2028), which requires audio description for prerecorded video unless the soundtrack already explains all important visual information.
- Professional human audio description commonly costs \$15–\$30+ per minute (or roughly \$7/minute at negotiated university rates, i.e. \$42,000 for 100 hours).

Swar is not intended to replace professional human describers; it aims to help creators, educators, archives, and blind viewers prepare and access descriptions when human description is unavailable or unaffordable.

## How It Works (Proposed Pipeline)

```mermaid
flowchart LR
    A[Local Video File] --> B[Listen: Speech & Quiet Gaps]
    A --> C[Look: Scene Changes & Keyframes]
    B --> D[Write: Context-Aware Descriptions]
    C --> D
    D --> E[Fit: Match Quiet Gaps]
    E --> F[Check: Human Review & Edit]
    F --> G[Speak: TTS & Audio Mix]
    G --> H1[Described Video]
    G --> H2[Separate Audio Track]
    G --> H3[WebVTT]
    G --> H4[Text Transcript]
```

See [Processing Pipeline](docs/architecture/processing-pipeline.md) for full stage details, failure modes, and validation requirements.

## Planned Capabilities (v1.0 Scope)

- Describe local video files in **English**, with **Hindi** descriptions and voice as an initial target (subject to native-speaker quality testing).
- Editable description lines linked to video timestamps with uncertainty indicators.
- Export described video, separate audio-description track, WebVTT timed text, and plain-text transcript.
- Concise and detailed description modes.
- Quiet-gap fitting (target: up to ~3 words per quiet second, pending validation) and optional **extended descriptions** (pausing video when essential information cannot fit naturally).
- Optional **bring-your-own AI key** for users whose devices cannot run local models well (explicitly discloses external frame transmission).
- Batch folder processing (CLI first, desktop later).

See [Product Requirements](docs/product/product-requirements.md) and [Scope and Non-Goals](docs/product/scope-and-non-goals.md).

## Platform Strategy & Development Order

Swar plans to ship one shared processing engine across four surfaces in sequence. Each phase starts only after the previous phase passes its quality gate.

| Phase | Platform | Focus | Status |
| --- | --- | --- | --- |
| 1 | **CLI** (Windows, macOS, Linux) | Fastest path to test quality, single-video & batch processing, draft/render workflow | Planned |
| 2 | **Web** (Browser-local) | Accessible editor, WebGPU local models, model download manager, output downloads | Planned |
| 3 | **Desktop** (Tauri) | Long videos, folder processing, larger local models, offline workflows | Planned |
| 4 | **Android** | Share-to-Swar workflow, on-device models where supported, fallback options | Planned |

See [Platform Strategy](docs/platforms/platform-strategy.md) and [Roadmap](docs/roadmap/roadmap.md).

## Privacy-First Philosophy

- Local processing is the default mode; videos are not uploaded to a Swar server.
- No user accounts are required for the planned local free experience.
- No analytics or tracking by default.
- External AI APIs are opt-in only, with session-scoped keys and explicit warnings that frames leave the device.

See [Privacy Principles](docs/privacy-and-security/privacy-principles.md) and [Threat Model](docs/privacy-and-security/threat-model.md).

## Architecture Overview

Swar follows a **shared-core architecture**: one engine containing gap detection, prompting, timing, fitting, and export logic, decoupled from AI models through swappable adapters and wrapped by thin platform interfaces. All technology and model choices (TypeScript, Mediabunny, FFmpeg, Transformers.js, Whisper, Qwen, Gemma, Supertonic, Kokoro, Tauri, LiteRT-LM) are **unvalidated research candidates**, not final commitments.

See [Architecture Overview](docs/architecture/overview.md) and [Technology Evaluation](docs/research/technology-evaluation.md).

## Roadmap (Tentative)

| Phase | Tentative Window | Exit Gate Summary |
| --- | --- | --- |
| Shared Core & CLI | Jan 2027 | 3 blind testers find descriptions helpful on ≥ 7 of 10 videos |
| Web Beta | Feb 2027 | Blind tester completes workflow unaided; 20 users try it |
| Quality Work & v1.0 | Mar – early Apr 2027 | Benchmark targets met; no known data-loss bugs |
| Desktop | Apr – May 2027 | 2-hour video completes; 100 monthly active web/CLI users |
| Android | May – Jul 2027 | Desktop stable; 1-minute clip tested on 2 mid-range phones |

All dates are tentative planning references for a single developer working with coding agents, not release commitments. See [Milestones](docs/roadmap/milestones.md).

## Documentation

Start at the [Documentation Index](docs/README.md) to browse all specifications:

- [Product](docs/product/vision.md) · Vision, problem, target users, requirements, features, non-goals, journeys, terminology
- [Architecture](docs/architecture/overview.md) · System design, pipeline, shared core, model adapters, data flow, ADRs
- [Platforms](docs/platforms/platform-strategy.md) · CLI, web, desktop, and Android plans
- [AI & Models](docs/ai-and-models/model-strategy.md) · Model candidates, adapter spec, license register
- [Accessibility](docs/accessibility/accessibility-principles.md) · WCAG, DCMP guidelines, screen readers, keyboard, blind user testing
- [Quality](docs/quality/quality-strategy.md) · MTG-AD benchmarking, metrics, hallucination prevention, release gates
- [Privacy & Security](docs/privacy-and-security/privacy-principles.md) · Data handling, threat model, AI safety
- [Research](docs/research/research-overview.md) · Competitive analysis, technology evaluation, hosting, feasibility, references
- [Roadmap](docs/roadmap/roadmap.md) · Tentative schedule, milestones, release strategy, future directions
- [Development](docs/development/development-principles.md) · Readiness, coding/testing/doc standards, release process
- [Decisions](docs/decisions/decision-register.md) · Central register of proposed, pending, and approved decisions

## Contributing

Contributions to documentation, accessibility review, research verification, and architecture feedback are welcome even before implementation begins.

- Read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report accessibility concerns using the **Accessibility Feedback** issue template.
- For security vulnerabilities, see [SECURITY.md](SECURITY.md).

## Licensing

- **Project code (proposed):** [Apache License 2.0](LICENSE).
- **AI models & voices:** Licensed separately by their respective authors. See [Model License Register](docs/ai-and-models/model-license-register.md).
- **Benchmark dataset:** MTG-AD data is CC-BY-4.0; its scoring code is Apache-2.0.

## Contact & Project Links

- **Primary domain:** [https://getswar.com](https://getswar.com)
- **Secondary domain:** [https://getswar.in](https://getswar.in)
- **Issues & Discussions:** [github.com/Manish-Nailwal/swar](https://github.com/Manish-Nailwal/swar)

> *Note on brand independence:* Swar is maintained as an independent open-source project. Vyom ([buildvyom.com](https://buildvyom.com) · [buildvyom.in](https://buildvyom.in)) is a potential parent brand whose positioning is not yet finalized.
