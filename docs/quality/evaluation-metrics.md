# Evaluation Metrics

> **Important:** Zero measurements have been collected yet. All Swar targets below are **proposals**, not achieved results.

## Proposed v1.0 Targets vs MTG-AD Human Study

| Metric | MTG-AD Human Score | Swar Proposed v1.0 Target | Notes |
| --- | --- | --- | --- |
| **Talking over speech** | 7.51 s / video | **Under 5 s / video** | Directly controlled by Swar's gap-fitting code. |
| **Event timing deviation** | 2.90 s off | **Under 4 s** | Depends on STT timestamps and keyframe selection. |
| **Event relevance score (0–1)** | 0.73 | **At least 0.65** | Strongly depends on VLM quality. |
| **Hallucination rate** | Not reported in read excerpts | **Establish baseline first, then set target** | Stop/rework if meaning-changing errors exceed 1 in 10 lines after tuning. |

## Additional Dimensions to Track

- **Description completeness:** Does the viewer understand key visual events?
- **Description usefulness:** Blind-tester comprehension quiz accuracy.
- **Human preference:** Blind comparison against baseline/human AD where feasible.
- **Language quality:** Naturalness, grammar, and pronunciation (English and Hindi separately).
- **Processing performance:** Wall-clock time, peak RAM/VRAM, and browser crash rate on 5-minute clips.
