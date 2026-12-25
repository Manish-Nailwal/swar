# Data Flow and Privacy Boundaries

## Local-First Mode (Default)

```mermaid
flowchart LR
    subgraph Device["User's Device (Trusted Boundary)"]
        FILE["Local Video File"]
        SWAR["Swar Core + Local Models"]
        OUT["Described Outputs & Draft JSON"]
    end
    HF["Hugging Face (Public Model Hosting)"]

    HF -. "One-time public model download (with consent)" .-> SWAR
    FILE --> SWAR
    SWAR --> OUT
```

In local mode:
- **No video frames, audio, transcripts, or descriptions leave the device.**
- Only public model weights are downloaded (once, after user consent showing download size).
- Users can verify local execution by disconnecting from the network after model download.

## Optional Bring-Your-Own AI Key Mode (Opt-In)

```mermaid
flowchart LR
    subgraph Device["User's Device"]
        FILE["Local Video File"]
        CORE["Swar Core + Session Key"]
    end
    subgraph External["Third-Party AI Provider"]
        API["External Vision/LLM API"]
    end

    FILE --> CORE
    CORE -- "Selected frames + context (explicit warning)" --> API
    API -- "Draft description text" --> CORE
```

When a user explicitly enables a BYO AI key:
- The API key is intended to stay in memory for the current session only (not persisted to a Swar server).
- The UI must warn that **selected video frames and dialogue context will be sent to that third-party provider**.
- Swar cannot control third-party retention policies; users should verify their chosen provider's privacy terms.

See [Privacy Principles](../privacy-and-security/privacy-principles.md) and [Data Handling](../privacy-and-security/data-handling.md).
