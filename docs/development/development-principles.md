# Development Principles & Readiness

Swar separates **documentation readiness** from **software implementation readiness**. The repository may be public while still in pre-development.

## Before Implementation Begins (Readiness Checklist)

- [ ] Product requirements (`REQ-*`) reviewed and approved by maintainer.
- [ ] Core architecture and adapter boundaries reviewed.
- [ ] **Week 1 feasibility tests** completed on 10 MTG-AD clips.
- [ ] Model and voice licenses verified (especially Supertonic OpenRAIL-M and Kokoro/eSpeak NG GPL).
- [ ] Accessibility requirements reviewed with blind/visually impaired input where feasible.
- [ ] Initial benchmark dataset and test cases prepared.
- [ ] Package manager, build tool, and TypeScript workspace decisions recorded as ADRs.
- [ ] Branch strategy confirmed (`main`, `feature/*`, `fix/*`, `docs/*`).
- [ ] CI/CD plan defined (only configure code CI once source code exists).
- [ ] Release and changelog process confirmed.

## When to Stop or Pivot

If Week 1 tests show that small local models do not help blind testers understand videos compared to having no descriptions, **stop and reconsider** (e.g., BYO-key-first or joining an existing open-source project) before writing full applications.
