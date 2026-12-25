# Keyboard Accessibility

Every task in Swar's web and desktop interfaces must be completable **using only a keyboard**.

## Core Requirements

- Logical DOM/tab order matching the intended workflow (Select file → Options → Process → Review → Export).
- Clearly visible focus indicator meeting contrast expectations on all interactive controls.
- No keyboard traps inside dialogs, players, or editors.
- Standard keys behave predictably: `Tab`/`Shift+Tab` move focus, `Enter`/`Space` activate controls, `Esc` cancels dialogs/menus.
- Single-key playback shortcuts (if added) must **never** activate while typing in text fields, must avoid clashing with screen-reader commands, and should be toggleable/documented.
- Skip links or landmark navigation to jump directly to the description editor or export controls.
