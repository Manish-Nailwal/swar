# Benchmark Methodology

## Proposed Dataset: MTG-AD

Swar proposes using **[MTG-AD](https://arxiv.org/html/2610.39955v1)** (2026) as its initial public evaluation benchmark:
- **433 videos and 8,126 descriptions** written by pairs of blind and sighted professionals.
- **Data license:** CC-BY-4.0 (verify attribution requirements before publishing derived artifacts).
- **Scoring code license:** Apache-2.0.

## Week 1 Feasibility Protocol (Before Full Build)

1. Select **10 diverse clips** from MTG-AD covering lectures, how-to tutorials, travel, and conversation.
2. Run **three small local candidate models** (e.g., Qwen3.5 0.8B, Qwen3.5 2B, Gemma 4 E2B) and **one large paid cloud model** as an upper-bound reference.
3. Score timing, relevance, and completeness using MTG-AD scripts.
4. Manually inspect every generated line for **invented details (hallucinations)**.
5. Play the best and worst outputs to **3 blind testers**.
6. Compare against Binclusive Studio and Omni Describer on the same clips.
7. Decide whether small local models are good enough to proceed as planned.

## Release Benchmark Reporting

For every future release, publish:
- Exact model versions, quantization, prompts, and hardware used.
- Full metric table vs previous release and human baseline.
- Hallucination examples and weak video categories.
- Date of run and reproducible command/config.
