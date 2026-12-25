# Product Requirements (v1.0 Draft)

All requirements below are currently **unbuilt**. Status values: `Proposed`, `Under Review`, `Approved`, `Implemented`, `Verified`, `Deferred`.

## Input

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-IN-01` | Select a local video file for processing. | Must | CLI, Web | User can load a local file without uploading it to a Swar server. | Media layer | Proposed |
| `REQ-IN-02` | Supported container/codec policy (MP4, WebM, etc.) verified per platform. | Must | CLI, Web | Tested matrix published; unsupported formats show clear accessible error. | Mediabunny / FFmpeg eval | Under Review |
| `REQ-IN-03` | User-controlled processing start, cancel, and progress reporting. | Must | CLI, Web | User explicitly starts processing (including model downloads) and can cancel cleanly. | Pipeline runner | Proposed |
| `REQ-IN-04` | Extract basic video metadata (duration, resolution, audio tracks). | Must | CLI, Web | Metadata displayed/logged accurately before processing begins. | Media layer | Proposed |

## Audio Analysis

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-AU-01` | Run speech recognition on the video soundtrack. | Must | Core | Produces transcript segments with text. | STT adapter (e.g., Whisper) | Proposed |
| `REQ-AU-02` | Extract word/segment-level speech timestamps. | Must | Core | Timestamps align closely enough to avoid talking over speech (< 5 s target overlap). | STT adapter | Proposed |
| `REQ-AU-03` | Identify quiet gaps suitable for narration. | Must | Core | Returns ordered list of non-speech intervals with start, end, and duration. | `REQ-AU-02` | Proposed |
| `REQ-AU-04` | Supply existing dialogue context to description generation. | Must | Core | Vision/text prompting receives nearby transcript so descriptions do not repeat speech. | `REQ-AU-01` | Proposed |
| `REQ-AU-05` | Detect important non-speech audio events where feasible. | Should | Core | Avoids talking over prominent sound effects or music cues (method TBD). | Audio analysis eval | Proposed |

## Visual Analysis

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-VI-01` | Detect visual scene changes across the video. | Must | Core | Samples meaningful transition points instead of processing every frame. | Media frame extraction | Proposed |
| `REQ-VI-02` | Extract representative keyframes for selected intervals. | Must | Core | Returns timestamped frames for each candidate gap/scene. | `REQ-VI-01` | Proposed |
| `REQ-VI-03` | Generate visual understanding of selected frames. | Must | Core | VLM adapter produces factual visual observations grounded in the frame. | VLM adapter | Proposed |
| `REQ-VI-04` | Read relevant on-screen text (slides, titles, captions). | Must | Core | Key on-screen text is captured when relevant to comprehension. | VLM adapter / OCR eval | Proposed |
| `REQ-VI-05` | Maintain contextual continuity across consecutive descriptions. | Must | Core | Prompt includes prior descriptions to avoid repetition and preserve object/setting references. | `REQ-VI-03` | Proposed |

## Description Generation

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-DG-01` | Support concise and detailed description modes. | Must | CLI, Web | User selects verbosity; output length reflects choice within gap constraints. | Prompt templates | Proposed |
| `REQ-DG-02` | Generate English audio descriptions. | Must | Core | Passes DCMP-aligned rubric and MTG-AD baseline evaluation. | VLM adapter | Proposed |
| `REQ-DG-03` | Generate Hindi descriptions and voice output (initial target). | Should | Core | Validated by native Hindi speakers before promising in v1.0 release. | VLM + Hindi TTS license/eval | Under Review |
| `REQ-DG-04` | Avoid unnecessary repetition of spoken dialogue or prior lines. | Must | Core | Prompt and post-check filter redundant phrasing. | `REQ-AU-04`, `REQ-VI-05` | Proposed |
| `REQ-DG-05` | Flag uncertainty instead of inventing unsupported details. | Must | Core | Low-confidence or ambiguous details marked for human review. | Prompting / review schema | Proposed |
| `REQ-DG-06` | Optional user-supplied external AI API key mode. | Should | CLI, Web | Session-only key storage; explicit warning before frames leave device. | Cloud adapter | Proposed |

## Timing

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-TM-01` | Estimate spoken duration of each description line. | Must | Core | Estimated duration closely tracks synthesized TTS output. | TTS adapter / rate model | Proposed |
| `REQ-TM-02` | Fit descriptions into quiet gaps without clipping speech. | Must | Core | Default target ≤ ~3 words per quiet second (subject to validation). | `REQ-AU-03`, `REQ-TM-01` | Under Review |
| `REQ-TM-03` | Support extended-description handling when gaps are too short. | Must | Core | Essential descriptions can trigger optional video pause instead of dropping content. | Export/player timing | Proposed |

## Human Review

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-HR-01` | Provide editable description lines with timestamps. | Must | Web (JSON in CLI) | Every generated line can be edited, deleted, or added before export. | Project JSON schema | Proposed |
| `REQ-HR-02` | Synchronize description editor with video playback. | Must | Web | Selecting a line jumps playback to its timestamp; keyboard accessible. | Player + UI | Proposed |
| `REQ-HR-03` | Display uncertainty indicators clearly to visual and screen-reader users. | Must | Web, CLI | Flagged lines announce status programmatically and visually. | `REQ-DG-05` | Proposed |
| `REQ-HR-04` | Require explicit user action/approval before final export. | Must | Web, CLI | Draft and render steps are separated or explicitly confirmed. | `REQ-HR-01` | Proposed |

## Export

| ID | Description | Priority | Platform | Acceptance Criteria | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-EX-01` | Export described video with mixed audio (gentle ducking). | Must | CLI, Web | Original audio dips slightly under AD voice and plays smoothly. | Audio mixer + encoder | Proposed |
| `REQ-EX-02` | Export separate audio-description track. | Must | CLI, Web | Standalone audio file aligned with original video timeline. | Audio mixer | Proposed |
| `REQ-EX-03` | Export WebVTT timed-text description file. | Must | CLI, Web | Valid WebVTT file usable by accessible web players. | Timing model | Proposed |
| `REQ-EX-04` | Export plain-text transcript (including AD). | Must | CLI, Web | Readable UTF-8 text suitable for braille displays or study notes. | Timing model | Proposed |
| `REQ-EX-05` | Batch-process folders of videos. | Should | CLI (v1), Desktop (later) | Processes multiple files sequentially with per-file status reporting. | CLI runner | Proposed |
