# Architecture Overview

Swar follows a single guiding architectural principle:

> **One shared processing engine, multiple platform interfaces.**

Because a small team or single developer cannot maintain four separate codebases, the timing, gap detection, prompting, fitting, and export logic should live in a single shared core, decoupled from AI models via swappable adapters and wrapped by thin platform shells.

> **Status:** Proposed architecture. All technology choices remain **unvalidated research candidates** pending feasibility testing.

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph Platforms["Platform Wrappers (Sequenced)"]
        CLI["CLI (Phase 1)"]
        WEB["Web App (Phase 2)"]
        DESK["Desktop / Tauri (Phase 3)"]
        AND["Android (Phase 4)"]
    end

    UI["Accessible Shared UI / Editor"]
    CORE["Shared Core Engine<br/>(gap finding, prompts, fitting, timing, exports)"]

    subgraph Adapters["Swappable Model & Media Adapters"]
        MEDIA["Media Adapter<br/>(Mediabunny / FFmpeg)"]
        STT["STT Adapter<br/>(e.g., Whisper)"]
        VLM["VLM Adapter<br/>(local / Ollama / LiteRT-LM / BYO API)"]
        TTS["TTS Adapter<br/>(e.g., Supertonic / Kokoro)"]
    end

    CLI --> CORE
    WEB --> UI
    DESK --> UI
    AND --> CORE
    UI --> CORE
    CORE --> MEDIA
    CORE --> STT
    CORE --> VLM
    CORE --> TTS
```

## Key Architectural Qualities

1. **Sequential model execution:** On consumer laptops (e.g., 4 GB VRAM baseline), load STT, VLM, and TTS one at a time and unload each before starting the next.
2. **Replaceable models:** Better small models appear every few months. Swapping a model must not require rewriting core timing or editing logic.
3. **Timing logic as the durable asset:** Gap selection, speech avoidance, extended-description pacing, and human editing workflows outlast any individual AI model.
4. **Local-first by default:** Platform wrappers own file I/O and local execution; optional cloud adapters require explicit opt-in and disclosure.

See also:
- [System Design](system-design.md)
- [Processing Pipeline](processing-pipeline.md)
- [Shared Core](shared-core.md)
- [Model Adapters](model-adapters.md)
- [Platform Architecture](platform-architecture.md)
- [Data Flow](data-flow.md)
- [Architecture Decisions](architecture-decisions/README.md)
