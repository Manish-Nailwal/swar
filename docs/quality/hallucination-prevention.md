# Hallucination Prevention

Small vision models can invent objects, actions, names, emotions, or text that are not in the video. For blind viewers, a **confident wrong description** can be worse than silence.

## Planned Mitigations

1. **DCMP-aligned system prompts:** Explicitly prohibit guessing names, emotions, intentions, or unreadable text.
2. **Dialogue grounding:** Supply existing transcript context so models do not contradict spoken facts.
3. **Uncertainty flags:** Mark low-confidence, blurry, or visually dense segments as needing review instead of forcing confident prose.
4. **Mandatory human-review step:** Separate draft generation from final export so creators and editors can inspect and fix lines.
5. **Public error tracking:** Measure and disclose meaning-changing hallucination rates in every release report.
6. **Course-correction threshold:** If tuning cannot reduce meaning-changing errors below **1 in 10 descriptions**, pause feature expansion and re-evaluate model choices or UX safeguards.
