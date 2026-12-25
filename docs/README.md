# Swar Documentation Index

Welcome to the documentation for **Swar** (*Give every video a voice.*).

> **Project status:** `Pre-development / Documentation and architecture preparation`. No application code or release exists yet. Proposed architectures, model candidates, dates, and metric targets are clearly marked throughout.

## 1. Product
- [Vision](product/vision.md) — Mission, philosophy, and subtitle/caption/AD distinctions.
- [Problem Statement](product/problem-statement.md) — Accessibility gap, regulatory drivers, and cost barrier.
- [Target Users](product/target-users.md) — Primary audiences, workflows, and needs.
- [Product Requirements](product/product-requirements.md) — Numbered v1.0 functional requirements with statuses.
- [Feature Specification](product/feature-specification.md) — v1.0 vs later feature matrix.
- [Scope and Non-Goals](product/scope-and-non-goals.md) — Explicit boundaries and exclusions.
- [User Journeys](product/user-journeys.md) — End-to-end workflows across user types.
- [Terminology](product/terminology.md) — Shared glossary.

## 2. Architecture
- [Architecture Overview](architecture/overview.md) — Shared-core design and high-level diagram.
- [System Design](architecture/system-design.md) — Component responsibilities and boundaries.
- [Processing Pipeline](architecture/processing-pipeline.md) — Stage-by-stage video-to-AD flow.
- [Shared Core](architecture/shared-core.md) — Core engine modules and invariants.
- [Model Adapters](architecture/model-adapters.md) — Decoupling STT, VLM, and TTS behind adapters.
- [Platform Architecture](architecture/platform-architecture.md) — How CLI, web, desktop, and Android wrap the core.
- [Data Flow](architecture/data-flow.md) — Privacy boundaries and data movement diagrams.
- [Architecture Decisions](architecture/architecture-decisions/README.md) — ADR index and template.

## 3. Platforms
- [Platform Strategy](platforms/platform-strategy.md) — Sequenced rollout and quality gates.
- [CLI](platforms/cli.md) — Phase 1 command-line tool.
- [Web](platforms/web.md) — Phase 2 browser-local application.
- [Desktop](platforms/desktop.md) — Phase 3 Tauri application.
- [Android](platforms/android.md) — Phase 4 mobile share-to-Swar application.

## 4. AI and Models
- [Model Strategy](ai-and-models/model-strategy.md) — Candidate selection, swapping, and sequential loading.
- [Speech Recognition](ai-and-models/speech-recognition.md) — Whisper candidates and timing needs.
- [Vision Models](ai-and-models/vision-models.md) — VLM candidates and 4 GB VRAM constraints.
- [Voice Synthesis](ai-and-models/voice-synthesis.md) — TTS candidates (Supertonic, Kokoro) and Hindi needs.
- [Model Adapter Specification](ai-and-models/model-adapter-specification.md) — Conceptual interfaces and contracts.
- [Model License Register](ai-and-models/model-license-register.md) — Licensing status and verification tracker.

## 5. Accessibility
- [Accessibility Principles](accessibility/accessibility-principles.md) — WCAG alignment and core commitments.
- [Audio Description Guidelines](accessibility/audio-description-guidelines.md) — DCMP Description Key rules.
- [Screen-Reader Requirements](accessibility/screen-reader-requirements.md) — NVDA, JAWS, VoiceOver, TalkBack needs.
- [Keyboard Accessibility](accessibility/keyboard-accessibility.md) — Keyboard-only workflows.
- [Testing with Blind Users](accessibility/testing-with-blind-users.md) — Paid tester protocol and feedback loops.

## 6. Quality
- [Quality Strategy](quality/quality-strategy.md) — Transparent, measurable evaluation philosophy.
- [Benchmark Methodology](quality/benchmark-methodology.md) — MTG-AD dataset and repeatable reporting.
- [Evaluation Metrics](quality/evaluation-metrics.md) — Proposed v1.0 targets vs human baselines.
- [Hallucination Prevention](quality/hallucination-prevention.md) — Mitigations, uncertainty flags, and human review.
- [Release Quality Gates](quality/release-quality-gates.md) — Gate criteria before advancing phases.

## 7. Privacy and Security
- [Privacy Principles](privacy-and-security/privacy-principles.md) — Local-first, no-tracking, no-account defaults.
- [Data Handling](privacy-and-security/data-handling.md) — Storage, keys, and external API disclosures.
- [Threat Model](privacy-and-security/threat-model.md) — Media, model, API, dependency, and AI risks.
- [AI Safety](privacy-and-security/ai-safety.md) — Responsible AI, safety warnings, and human oversight.

## 8. Research
- [Research Overview](research/research-overview.md) — Source report summary, facts vs assumptions, limits.
- [Competitive Analysis](research/competitive-analysis.md) — Existing tools and the open gap.
- [Technology Evaluation](research/technology-evaluation.md) — Shortlisted stack candidates and alternatives.
- [Hosting and Infrastructure](research/hosting-and-infrastructure.md) — Cloudflare Pages, Hugging Face, GitHub, Render.
- [Feasibility and Constraints](research/feasibility-and-constraints.md) — Week 1 tests, hardware baseline, WebGPU.
- [References](research/references.md) — Original research URLs and citation dates.

## 9. Roadmap
- [Roadmap](roadmap/roadmap.md) — Tentative 5-phase build plan.
- [Milestones](roadmap/milestones.md) — Objectives, deliverables, and exit conditions.
- [Release Strategy](roadmap/release-strategy.md) — Versioning, channels, and distribution.
- [Future Directions](roadmap/future-directions.md) — Post-1.0 ideas and sustainability options.

## 10. Development
- [Development Principles](development/development-principles.md) — Readiness separation and pre-code checklist.
- [Coding Standards](development/coding-standards.md) — Proposed conventions for future implementation.
- [Testing Strategy](development/testing-strategy.md) — Unit, integration, benchmark, and A11y testing plan.
- [Documentation Standards](development/documentation-standards.md) — Writing, status tags, and link rules.
- [Release Process](development/release-process.md) — Future release workflow and checklist.

## 11. Decisions
- [Decision Register](decisions/decision-register.md) — Pending, proposed, and approved decisions across Swar.
