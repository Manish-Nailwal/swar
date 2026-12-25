# Contributing to Swar

Thank you for your interest in contributing to **Swar**.

> **Current status:** Swar is in its **pre-development / documentation and architecture preparation** stage. There is no application code to compile or run yet.

## Ways to Contribute Right Now

1. **Accessibility feedback:** Review our [accessibility principles](docs/accessibility/accessibility-principles.md), [audio description guidelines](docs/accessibility/audio-description-guidelines.md), and [screen-reader requirements](docs/accessibility/screen-reader-requirements.md). Flag gaps or unrealistic assumptions.
2. **Product & requirements review:** Challenge or refine requirements in [`docs/product/`](docs/product/product-requirements.md).
3. **Technical & research verification:** Help verify model sizes, browser WebGPU behavior, voice licenses, or hosting limits listed in [`docs/research/`](docs/research/research-overview.md) and [`docs/ai-and-models/`](docs/ai-and-models/model-license-register.md).
4. **Documentation improvements:** Fix broken links, clarify ambiguous wording, or improve Mermaid diagrams.
5. **Architecture discussion:** Comment on open proposals in [`docs/decisions/decision-register.md`](docs/decisions/decision-register.md) via GitHub Discussions or Issues.

### Future Contribution Paths (Once Implementation Begins)

- Add a language (voice adapter + 10 checked sample descriptions).
- Add a model adapter with a benchmark run.
- Improve description rules for a video genre (e.g., lectures, tutorials, cooking).
- Report misleading or poorly timed AI descriptions.

## How to Submit a Change

1. Check existing issues and discussions to avoid duplicating work.
2. Fork the repository and create a branch from `main`:
   - `docs/<short-topic>` for documentation updates
   - `feature/<short-topic>` for future features
   - `fix/<short-topic>` for future bug fixes
3. Keep changes focused and well-scoped.
4. Distinguish clearly between **verified facts**, **research citations**, **proposals**, and **unvalidated assumptions**.
5. Do not claim features are implemented, tested, or legally compliant without evidence.
6. Ensure every internal Markdown link resolves cleanly.
7. Open a pull request using the repository PR template.

## Documentation Standards

- Use **Swar** consistently as the product name.
- Write in clear, screen-reader-friendly Markdown (descriptive link text, logical heading hierarchy, concise tables, alt text for images when added).
- See [Documentation Standards](docs/development/documentation-standards.md) for full details.

## Accessibility First

Accessibility is a core engineering requirement, not an afterthought. If you are blind, visually impaired, or an assistive technology user, your feedback carries high priority. Use the **Accessibility Feedback** issue template or open a discussion.

## Code of Conduct

All participants are expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).

## Licensing of Contributions

By contributing to this repository, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE) (unless explicitly stated otherwise for specific third-party research references or assets).
