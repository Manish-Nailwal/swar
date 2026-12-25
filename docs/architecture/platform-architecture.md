# Platform Architecture

```mermaid
flowchart TB
    CORE["Shared Core + Model Adapters"]

    subgraph P1["Phase 1: CLI"]
        CLI_IO["Node.js FS + FFmpeg"]
    end
    subgraph P2["Phase 2: Web (Static)"]
        WEB_IO["Browser File API + Mediabunny + WebGPU"]
    end
    subgraph P3["Phase 3: Desktop (Tauri)"]
        DESK_IO["Tauri Shell + FFmpeg + Local Models"]
    end
    subgraph P4["Phase 4: Android"]
        AND_IO["Share Intent + LiteRT-LM + Fallback"]
    end

    UI["Accessible Shared Web UI"]

    CLI_IO --> CORE
    WEB_IO --> UI --> CORE
    DESK_IO --> UI
    AND_IO --> CORE
```

## Platform Comparison

| Concern | CLI | Web | Desktop (Tauri) | Android |
| --- | --- | --- | --- | --- |
| Media I/O | FFmpeg (user-installed) | Mediabunny + browser codecs | FFmpeg | Android media stack (TBD) |
| Primary AI runtime | Ollama / Transformers.js | Transformers.js (WebGPU) | Ollama / local runtime | LiteRT-LM (device-dependent) |
| Review interface | Draft JSON + external editor | Built-in accessible editor | Reuses Web UI | Simplified mobile flow |
| Video size limit (initial) | Hardware-limited | ~10 min / 500 MB (proposed) | Long videos (e.g., 2 hr target) | Short clips initially |
| Hosting/distribution | GitHub / npm (future) | Cloudflare Pages (static) | GitHub Releases | GitHub / F-Droid first |

> All runtime pairings above are proposed candidates, not finalized engineering commitments.
