# Testing Strategy (Proposed)

Once software implementation begins, Swar will test across five layers:

1. **Unit tests:** Gap finding, duration estimation, fitting logic, WebVTT/transcript serialization, and schema validation (deterministic fixtures).
2. **Integration tests:** Adapter lifecycle (`load` → `run` → `dispose`), draft-then-render roundtrips, and FFmpeg/Mediabunny media handling.
3. **Quality benchmark:** Repeatable MTG-AD scoring tracking speech overlap, timing deviation, relevance, and hallucination rate.
4. **Automated accessibility checks:** Keyboard focus, semantic landmarks, and contrast checks (necessary but not sufficient alone).
5. **Manual & blind-user testing:** Real screen-reader walkthroughs (NVDA, VoiceOver, TalkBack) and paid blind-tester comprehension sessions per phase gate.
