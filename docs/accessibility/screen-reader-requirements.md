# Screen-Reader Requirements

All interactive surfaces (Web first, then Desktop and Android) must be designed and tested with real screen readers.

## Target Assistive Technologies

- **Windows:** NVDA (primary open-source testing target) and JAWS.
- **macOS / iOS:** VoiceOver.
- **Android (Phase 4):** TalkBack.

## Functional Requirements for Screen Readers

1. **Model download consent:** Announce exact download size, local/remote execution mode, and license notice before downloading.
2. **Progress updates:** Announce stage transitions (e.g., "Listening for speech", "Describing scene 4 of 12", "Ready for review") via polite ARIA live regions — never spam every percentage tick.
3. **Description editor:** Each line exposes its timestamp, text, uncertainty status ("Needs review"), and actions (Play from here, Edit, Delete, Approve) with descriptive labels.
4. **Video playback conflict avoidance:** Provide shortcuts that do not collide with NVDA/JAWS browse-mode keys.
5. **Export feedback:** Clearly announce when files are ready and confirm save/download completion.
6. **Documentation:** Keep Markdown headings sequential, links descriptive, and tables concise so contributors using screen readers can read every doc easily.
