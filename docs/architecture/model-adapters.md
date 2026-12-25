# Model Adapters

Every AI capability in Swar sits behind a small, replaceable adapter contract. Better small models arrive every few months; swapping one should not require changing core pipeline logic.

## AI Model Interaction Diagram

```mermaid
flowchart LR
    CORE["Shared Core Pipeline"]
    CORE --> STT["STT Adapter Interface"]
    CORE --> VLM["VLM Adapter Interface"]
    CORE --> TTS["TTS Adapter Interface"]

    STT --> STT1["Transformers.js Whisper (local)"]
    VLM --> VLM1["Transformers.js WebGPU (browser)"]
    VLM --> VLM2["Ollama (CLI / Desktop)"]
    VLM --> VLM3["LiteRT-LM (future Android)"]
    VLM --> VLM4["BYO API Key (opt-in remote)"]
    TTS --> TTS1["Supertonic (optional download)"]
    TTS --> TTS2["Kokoro (optional download)"]
```

## Design Rules

- **Lifecycle management:** Adapters must support explicit `load()`, `run()`, and `dispose()` / unload hooks so low-memory devices run only one model at a time.
- **Capability disclosure:** Each adapter declares whether it runs **locally** or **remotely**, its approximate download size, required hardware features (e.g., WebGPU / `shader-f16`), and license metadata.
- **Graceful cancellation:** Support abort signals for long inference steps.
- **Consistent error categories:** Out-of-memory, missing model, unsupported hardware, cancelled, and rate-limit/auth errors (for BYO API).

See [Model Adapter Specification](../ai-and-models/model-adapter-specification.md) for conceptual input/output contracts.
