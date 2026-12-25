# Threat Model (Pre-Development)

This initial threat model identifies key security and accessibility risks to address during design and implementation.

| Threat | Surface | Potential Impact | Planned Mitigation |
| --- | --- | --- | --- |
| **Malicious video files** | CLI (FFmpeg), Web (Mediabunny/codecs), Desktop | Crashes, memory exhaustion, codec exploits. | Keep media libraries updated; enforce size limits on web; sandbox decoding where supported. |
| **Untrusted media metadata** | Project JSON, WebVTT, transcripts | XSS in web editor, command injection in CLI. | Escape all rendered text; never interpolate metadata into shell strings; validate schemas. |
| **Unsafe external model integrations** | BYO AI API adapter | Unexpected data exfiltration or SSRF. | Explicit opt-in warning; allowlist/validate endpoints; send only selected keyframes & context. |
| **API-key exposure** | Web memory, CLI logs, URLs | Unauthorized billing or abuse. | Session-only memory in web; never print keys in logs, crash reports, or exports. |
| **Malicious model files** | Hugging Face downloads | Arbitrary code execution / tampered weights. | Prefer safe weight formats (e.g., ONNX/safetensors); pin revisions & checksums where feasible. |
| **Dependency vulnerabilities** | npm / Tauri / native packages | Supply-chain compromise. | Minimal dependencies, lockfiles, automated audits once code exists. |
| **Untrusted user-generated descriptions** | Shared WebVTT/JSON drafts | Injection or misleading content. | Treat imported drafts as untrusted text; sanitize display. |
| **Misleading AI hallucinations** | VLM output | Blind viewer receives false information. | DCMP prompts, uncertainty flags, mandatory human review, public error rate. |
| **High-stakes misuse** | Medical, legal, emergency videos | Real-world harm from inaccurate AD. | Explicit safety disclaimer discouraging reliance for critical instructions. |
