# Accessibility Principles

Accessibility is a **core engineering requirement** for Swar, not an optional feature or post-launch polish.

> **Disclaimer:** Swar does not claim WCAG certification or legal accessibility compliance. Actual compliance claims require formal auditing and testing.

## Core Commitments

1. **WCAG 2.1 AA alignment as the baseline target** for all user interfaces (web and desktop) and documentation.
2. **Screen-reader parity:** Every core action — file selection, settings, progress monitoring, playback, line editing, uncertainty review, and export — must work with screen readers without sight.
3. **Keyboard-only operation:** Zero mouse-only workflows; predictable tab order, visible focus indicators, and non-conflicting shortcuts.
4. **Semantic structure:** Proper headings, landmarks, buttons, form labels, and programmatically associated error messages.
5. **Meaningful live announcements:** Processing progress, model download status, errors, and completion are announced cleanly via ARIA live regions without overwhelming the user.
6. **Accessible audio controls:** Clear labels for play/pause, seek, mute, original volume, AD volume, and jump-to-description actions.
7. **Clear, actionable errors:** Plain-language messages explaining what failed, why, and what the user can try next.
8. **Co-design with blind users:** Involve paid blind and visually impaired testers at the end of every phase.
