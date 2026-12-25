# Privacy Principles

1. **Local processing by default:** In local mode, videos, audio tracks, transcripts, and descriptions remain on the user's device and are not sent to a Swar server.
2. **Verifiable offline operation:** After public model weights are downloaded, users should be able to confirm local execution by disconnecting from the network.
3. **No tracking by default:** No telemetry, behavioral analytics, or advertising trackers in the planned free experience.
4. **No mandatory accounts:** The local free version requires no sign-up or email.
5. **User-controlled processing:** Explicit confirmation before downloading large models or running external API calls.
6. **Transparent external AI disclosure:** If a user supplies their own AI API key, Swar must warn clearly that selected video frames and context leave the device and go to that provider.
7. **Minimal storage:** Do not store user videos or personal information unnecessarily.

> **Important:** Browser storage behavior (such as IndexedDB/Cache API eviction or memory clearing) has not yet been tested or implemented. Swar makes no unverified claims about browser memory erasure.
