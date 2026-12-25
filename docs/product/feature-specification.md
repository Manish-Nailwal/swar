# Feature Specification

Comparison of intended **v1.0 scope** versus **later releases**, derived from the project research report.

| Feature | v1.0 | Later | Rationale |
| --- | --- | --- | --- |
| Describe a local video file in English | Yes | — | Core accessibility job. |
| Hindi descriptions and voice | Target (conditional) | More languages | Strong differentiator; held back if native-speaker voice quality fails testing. |
| Edit every description line before export | Yes | — | AI makes mistakes; human review is mandatory for trustworthy output. |
| Export described video, AD audio track, WebVTT, transcript | Yes | — | Publishers, educators, and braille readers need different output formats. |
| Extended descriptions (pause video when gap is too short) | Yes | — | Educational lectures often have continuous speech with no quiet gaps. |
| Concise vs detailed description modes | Yes | — | Different blind viewers prefer different levels of detail. |
| Bring-your-own AI API key | Yes (optional) | — | Helps users with older hardware or higher accuracy needs. |
| Batch folder processing | CLI | Desktop | Needed by archives and universities. |
| Ask a question about a scene (Q&A) | No | Yes | Useful, but a separate product workflow. |
| Live description of screens or meetings | No | Maybe | Already served by tools like Binclusive Studio; high real-time complexity. |
| Hosted pay-per-minute processing | No | If demanded | Requires spending controls and sustainability validation; never free beyond a short demo. |
| Team review workspace | No | After ≥ 5 orgs ask | Better served after single-user core quality is proven. |

> **Status:** All features above are planned and unimplemented.
