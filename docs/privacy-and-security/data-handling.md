# Data Handling

## Boundaries by Platform

| Platform | Video & Audio | Model Weights | Draft Edits | BYO API Keys (Opt-In) |
| --- | --- | --- | --- | --- |
| **CLI** | Read from local disk; written to user-specified path. | Cached locally (user-controlled). | Saved as local JSON (e.g., `.swar.json`). | Passed via env/session; never logged. |
| **Web** | Processed in browser; never uploaded in local mode. | Cached by browser after user consents to download size. | Local session/export (exact persistence TBD). | Intended for in-memory session only; never persisted on a Swar server. |
| **Desktop** | Local disk processing. | Local disk storage. | Local project files. | Session/local config policy TBD. |
| **Android** | Local device / share intent. | App-managed local download. | Local storage. | Session-only policy TBD. |

## User Responsibility

- Users must confirm they have the legal right/permission to process the video they supply.
- Swar makes no claims about third-party API providers' data retention when a user opts into BYO API mode.
