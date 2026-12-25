# Platform Strategy

Swar plans to deliver one shared core engine across four platforms **sequentially**, not simultaneously. Starting the next platform depends on passing the previous platform's quality gate.

| Order | Platform | Role | Key Gate to Advance |
| --- | --- | --- | --- |
| 1 | [CLI](cli.md) | Fastest path to test model quality, timing, and batch workflows. | 3 blind testers say descriptions help on ≥ 7 of 10 videos. |
| 2 | [Web](web.md) | Zero-install, browser-local accessible editor hosted on static infrastructure. | Blind tester completes full workflow unaided; 20 users try it. |
| 3 | [Desktop](desktop.md) | Long videos, folder processing, larger local models, offline workflows. | 2-hour video completes without crashing; 100 monthly active web/CLI users. |
| 4 | [Android](android.md) | Share-to-Swar workflow on mobile with on-device model where supported. | Desktop stable; 1-minute clip passes on 2 mid-range phones. |

## Why This Order?

- Building CLI first isolates **description quality and timing** from browser memory limits and UI complexity.
- Web follows quickly to reach blind viewers, teachers, and creators without installation barriers or server GPU costs.
- Desktop solves long-duration and large-folder workflows using the same web UI inside a lightweight shell.
- Android comes last because mobile memory/battery limits and on-device model execution carry the highest platform risk.
