# Testing with Blind Users

Automated checks cannot tell whether an audio description actually helps someone understand a video. Paid testing with blind and visually impaired participants is required at the end of every phase.

## Recruitment & Compensation

- Recruit **5 to 7 blind and low-vision testers** (initial target through communities such as AppleVis, NVDA user groups, and Indian blind associations).
- **Pay testers fairly** for their time. Do not rely solely on unpaid volunteer feedback for release gates.
- Aim to include both English and Hindi speakers where relevant.

## Testing Protocol

1. **Task completion (UX):** Can the tester complete the core workflow unaided with their own screen reader?
2. **Comprehension questions:** Ask what happened in the video and what was shown on screen — measure **understanding**, not merely subjective liking.
3. **Failure inspection:** Log missed visual facts, misleading hallucinations, speech overlaps, awkward pacing, and confusing UI labels.
4. **Phase gate criteria:**
   - **CLI:** 3 blind testers report descriptions help on at least 7 of 10 videos.
   - **Web beta:** At least 1 blind tester completes all 5 workflow steps unaided.
   - **v1.0 & later:** Feedback folded into fixes and published openly alongside benchmark scores.

*Note on prior research:* The MTG-AD study tested 7 blind and low-vision participants who preferred human AD 53.6% vs AI 46.4% of the time — encouraging, but a small sample.
