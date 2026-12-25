# Model & Dependency License Register

> **Important:** Swar's proposed **Apache-2.0** license applies only to Swar's own project code. AI model weights, voice assets, third-party libraries, and benchmark datasets retain their own licenses and **must be individually verified before distribution or commercial use**.

*Snapshot based on initial research dated 25 December 2026. Not legal advice.*

| Component | Category | Reported License | Redistribution / Use Notes | Verification Status |
| --- | --- | --- | --- | --- |
| **Swar codebase** | Project code | Apache-2.0 (proposed) | Permissive with patent grant. | Approved for repo |
| **Mediabunny** | Web media library | MPL-2.0 | File-level copyleft on modified library files. | Needs verification |
| **FFmpeg** | CLI/desktop media | Varies by build (LGPL/GPL) | User-installed initially; verify flags if ever bundled. | Needs verification |
| **Transformers.js** | Inference runtime | Apache-2.0 | Permissive. | Needs verification |
| **Whisper** | STT model | MIT | Permissive. | Needs verification |
| **Qwen3.5 / Qwen3-VL** | VLM weights | Apache-2.0 (reported) | Confirm exact license card on Hugging Face per checkpoint. | Needs verification |
| **SmolVLM 256M** | VLM weights | Unchecked | Verify exact model card before use. | Pending |
| **Gemma 4 E2B** | VLM weights | Custom/verify terms | Check Google Gemma license & redistribution clauses. | Pending |
| **Supertonic 3** | TTS code & weights | Code: MIT · Weights: **OpenRAIL-M** | OpenRAIL-M imposes behavioral/use restrictions; keep optional. | **High priority check** |
| **Kokoro (`kokoro-js`)** | TTS package/deps | Depends on **eSpeak NG (GPL)** | GPL implications if bundled/distributed; no Hindi in browser pkg. | **High priority check** |
| **Tauri** | Desktop framework | MIT or Apache-2.0 | Dual-licensed. | Needs verification |
| **MTG-AD dataset** | Evaluation data | CC-BY-4.0 | Attribution required; do not redistribute raw media improperly. | Needs verification |
| **MTG-AD scoring code** | Evaluation code | Apache-2.0 | Permissive. | Needs verification |
