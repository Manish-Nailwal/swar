# Target Users

| Audience | Problem | Workflow | Expected Output | Relevant Platform | Key Considerations |
| --- | --- | --- | --- | --- | --- |
| **Blind & visually impaired viewers** | Cannot see actions, text, or context in videos shared by friends or family. | Select/share a local video, pick language/detail, hear descriptions. | Spoken described video or audio track. | Web, later Android | Full screen-reader & keyboard usability; fast comprehension; no account required. |
| **Teachers & course teams** | Large backlogs of lecture videos need accessible descriptions before deadlines. | Batch or individually draft descriptions, review/edit slides & text, export. | Described video, WebVTT, transcript, extended AD where lectures lack gaps. | Web, Desktop, CLI | Lecture slides often have zero quiet gaps; human review is essential for accuracy. |
| **Video creators** | Want to publish accessible versions without paying \$15–\$30+/min. | Upload local file into Swar, edit AI draft, approve, export alongside master video. | Described video, separate AD track, WebVTT. | Web, Desktop | Must preserve original audio quality with gentle ducking; clear export formats. |
| **Accessibility teams** | Need repeatable drafts, review steps, and transparent quality metrics. | Generate drafts, inspect uncertainty flags, edit wording to DCMP-style rules. | Editable JSON project, WebVTT, transcript, AD track. | Web, Desktop, CLI | Never claim legal compliance automatically; document limitations clearly. |
| **Developers** | Need a scriptable, open-source engine and replaceable model adapters. | Run CLI commands, integrate core library, or contribute adapters. | CLI exit codes, JSON drafts, rendered media. | CLI | Apache-2.0 code, clear adapter contracts, cross-platform support. |
| **Digital archives & libraries** | Hold large local video collections that cannot be sent to cloud APIs or priced per minute. | Run automated batch jobs over folders, queue drafts for review. | Batch drafts, WebVTT, transcripts, described videos. | CLI, later Desktop | Privacy/local-only requirement; resumable processing; deterministic output. |
| **Organizations with large video collections** | High total cost of manual description across hundreds of hours. | Combine local batch drafting with human QA workflows. | Consistent multi-format accessibility assets. | CLI, Desktop (future team workspace) | Separate licensing check required before commercial deployment. |

> **Note:** Target user workflows are derived from initial desk research. No formal user interviews have been conducted yet.
