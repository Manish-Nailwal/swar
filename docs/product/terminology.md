# Terminology

| Term | Meaning in Swar |
| --- | --- |
| **AD (Audio Description)** | Spoken narration describing key visual elements during natural pauses in a video's audio. |
| **Extended AD** | Audio description that pauses video playback so essential descriptions can be spoken when quiet gaps are insufficient. |
| **Quiet gap** | An interval where dialogue (and ideally key audio events) is absent long enough to insert spoken description. |
| **Audio ducking** | Temporarily lowering the original video's volume while the AD voice speaks, then restoring it smoothly. |
| **Local-first** | Running AI inference on the user's own hardware by default rather than uploading videos to a remote server. |
| **Model adapter** | A thin interface decoupling Swar's core logic from any specific speech, vision, or voice model/runtime. |
| **VLM** | Vision-Language Model capable of interpreting extracted video frames and generating descriptive text. |
| **STT** | Speech-to-Text model (e.g., Whisper) used to transcribe dialogue and produce timestamps. |
| **TTS** | Text-to-Speech model used to synthesize spoken audio descriptions. |
| **WebGPU** | Browser API enabling hardware-accelerated model inference on the user's GPU. |
| **Uncertainty flag** | Marker indicating a generated description may be incomplete, ambiguous, or unreliable and needs human review. |
| **MTG-AD** | Public 2026 audio-description benchmark dataset used as Swar's proposed evaluation baseline. |
| **DCMP Description Key** | Established US guidance on writing clear, objective audio descriptions. |
| **Draft / Render split** | Two-step workflow separating AI generation (editable draft) from final audio synthesis and video mixing. |
