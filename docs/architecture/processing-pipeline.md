# Processing Pipeline

Swar transforms a local video into editable, synchronized audio descriptions through a staged pipeline. Exact algorithms and thresholds remain subject to implementation and testing.

## Pipeline Diagram

```mermaid
flowchart LR
    S1[1. Video Input] --> S2[2. Audio Extract]
    S2 --> S3[3. STT & Timestamps]
    S3 --> S4[4. Quiet-Gap Detection]
    S1 --> S5[5. Scene-Change Detection]
    S5 --> S6[6. Keyframe Selection]
    S4 --> S7[7. Context-Aware Description]
    S6 --> S7
    S7 --> S8[8. Length Estimation]
    S8 --> S9[9. Timing & Gap Fitting]
    S9 --> S10[10. Human Review & Edit]
    S10 --> S11[11. Voice Synthesis]
    S11 --> S12[12. Audio Mixing / Ducking]
    S12 --> S13[13. Output Generation]
```

## Stage Breakdown

| # | Stage | Purpose | Inputs | Outputs | Key Failure Cases | Validation Needed |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Video input** | Validate file, permissions, and size/duration limits. | Local file path/handle | Video metadata | Corrupt file, unsupported codec, OOM | Codec support matrix per platform |
| 2 | **Audio extraction** | Separate soundtrack for analysis. | Video stream | PCM/mono audio track | Silent video (no audio track) | Handle videos without audio gracefully |
| 3 | **Speech-to-text** | Transcribe dialogue and capture timestamps. | Audio track | Timed transcript | Inaccurate timestamps, noisy speech, Hindi accuracy | Benchmark overlap error vs ground truth |
| 4 | **Quiet-gap detection** | Locate non-speech intervals suitable for AD. | Transcript + audio energy | Ordered gap list | Important SFX/music misclassified as quiet | Threshold tuning on MTG-AD |
| 5 | **Scene-change detection** | Identify meaningful visual transitions. | Video frames | Transition timestamps | Static slides with subtle text edits missed | Compare histogram/diff vs fixed-interval sampling |
| 6 | **Keyframe selection** | Choose representative frames to minimize VLM calls. | Video + transitions + gaps | Timestamped keyframes | Missing peak action moment | Balance frame count vs latency |
| 7 | **Description generation** | Draft factual, non-redundant visual descriptions. | Frames, dialogue, prior AD, rules | Raw draft lines + uncertainty flags | Hallucinations, repeating dialogue, verbosity | MTG-AD relevance + hallucination audit |
| 8 | **Length estimation** | Estimate spoken duration before synthesis. | Draft text + language/voice | Estimated seconds | Estimate differs from actual TTS speed | Calibrate words/sec per voice (English & Hindi) |
| 9 | **Timing & gap fitting** | Fit lines into quiet gaps or mark extended pauses. | Drafts + gaps + estimates | Timed AD script | Talking over speech, awkward truncation | Validate ~3 words/sec guideline |
| 10 | **Human review** | Let a user edit, delete, reorder, and approve lines. | Timed AD script + video | Approved script JSON | Unsaved edits lost, poor screen-reader UX | Blind tester walkthrough |
| 11 | **Voice synthesis** | Render approved text into spoken clips. | Approved script + voice | Audio segments | Pronunciation errors, Hindi voice quality | Native speaker review + license check |
| 12 | **Audio mixing** | Place clips at timestamps and duck original audio. | Original audio + AD clips | Mixed audio track | Clipping, jarring volume drops | Listening test across speech/music |
| 13 | **Output generation** | Export video, AD track, WebVTT, and transcript. | Video + mixed audio + script | Final deliverables | Sync drift, invalid WebVTT | Automated validator + player checks |
