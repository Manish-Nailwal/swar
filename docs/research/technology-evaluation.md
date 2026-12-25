# Technology Evaluation (Unvalidated Candidates)

All items below are **research candidates**, not approved architecture decisions.

| Technology | Purpose | Proposed Platform | Why Shortlisted | Alternatives | License Note | Validation Status |
| --- | --- | --- | --- | --- | --- | --- |
| **TypeScript** | Shared core, adapters, UI | All | One codebase for CLI, Web, Desktop. | Python, Rust | Apache-2.0 | Unvalidated |
| **Mediabunny** | Browser video read/write | Web | Works with browser codecs without heavy WASM FFmpeg. | FFmpeg.wasm | MPL-2.0 (verify) | Unvalidated |
| **FFmpeg** | Local media read/write/mix | CLI, Desktop | Mature, universal codec support. | GStreamer | LGPL/GPL by build | Unvalidated |
| **Transformers.js** | Local ML inference | Web, CLI | Runs Whisper & small VLMs in JS/WebGPU. | ONNX Runtime direct, WebLLM | Apache-2.0 | Unvalidated |
| **Whisper** | STT + timestamps | All | Strong accuracy, open weights, MIT license. | Faster-Whisper, Vosk | MIT | Unvalidated |
| **Qwen3.5 / Qwen3-VL** | Local VLM | Web, CLI, Desktop | Reportedly fits 4 GB VRAM; Apache-2.0. | SmolVLM, Gemma 4 | Apache-2.0 (verify weights) | Unvalidated |
| **Ollama** | Local model runner | CLI, Desktop | Simple local setup for 2B–E2B models. | llama.cpp direct | MIT | Unvalidated |
| **Supertonic 3 / Kokoro** | TTS voice synthesis | Web, CLI, Desktop | Candidate open voices; Supertonic lists Hindi. | Piper, system TTS | **OpenRAIL-M / GPL dep — verify** | Unvalidated |
| **Tauri** | Desktop app shell | Desktop | Small installer reusing web UI. | Electron | MIT / Apache-2.0 | Unvalidated |
| **LiteRT-LM** | Mobile on-device LLM/VLM | Android | Runs Gemma 4 E2B on capable phones. | ExecuTorch, llama.cpp | Verify terms | Unvalidated |
| **Cloudflare Pages** | Static web hosting | Web | Generous free tier; zero server GPU needed. | GitHub Pages, Netlify | SaaS terms | Re-verify limits |
| **Hugging Face** | Public model file hosting | Web, CLI | Hosts large weights with browser caching. | Cloudflare R2 | Hub terms | Re-verify limits |
| **GitHub** | Source, issues, releases, CI | Project | Standard open-source host. | GitLab, Codeberg | SaaS terms | Active |
