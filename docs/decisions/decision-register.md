# Decision Register

Central tracker of product, licensing, branding, and technical decisions. **Proposed** items are not yet approved engineering commitments.

| ID | Topic | Summary | Status | Notes / Next Step |
| --- | --- | --- | --- | --- |
| `DEC-001` | Product name | Official name is **Swar** (`getswar.com`, `getswar.in`). Earlier research name replaced. | Approved | Verify npm/PyPI package name and trademark before publishing code. |
| `DEC-002` | Parent brand (Vyom) | Keep Swar independent; Vyom (`buildvyom.com`, `buildvyom.in`) is optional/unfinalized. | Approved | Revisit only if parent-brand positioning is finalized. |
| `DEC-003` | Project code license | Use **Apache-2.0** for Swar's repository code. | Approved (repo) | Separate license verification required for every model/voice. |
| `DEC-004` | Shared-core architecture | One shared processing engine behind swappable adapters wrapped across 4 platforms. | Proposed | Review during pre-implementation architecture sign-off. |
| `DEC-005` | Platform rollout order | CLI → Web → Desktop → Android, gated by phase checks. | Proposed | Confirm after Week 1 feasibility test. |
| `DEC-006` | Primary language stack | TypeScript across core, adapters, and UI. | Proposed | Create ADR once feasibility and tooling decisions are approved. |
| `DEC-007` | Media stack | Mediabunny (Web) + FFmpeg (CLI/Desktop). | Under Review | Verify codec matrix and FFmpeg distribution approach. |
| `DEC-008` | STT, VLM, and TTS models | Whisper, Qwen3.5/3-VL, SmolVLM, Gemma 4 E2B, Supertonic 3, Kokoro. | Under Review | Run Week 1 MTG-AD benchmark & verify TTS licenses. |
| `DEC-009` | Hindi in v1.0 | Include Hindi descriptions and voice as an initial target. | Under Review | Contingent on native-speaker voice quality & license clearance. |
| `DEC-010` | Benchmark & targets | Use MTG-AD with < 5s overlap, < 4s timing error, ≥ 0.65 relevance. | Proposed | Establish real baseline in Week 1 before locking targets. |
| `DEC-011` | Hosting strategy | Static Cloudflare Pages + Hugging Face model weights + GitHub releases. | Proposed | Re-verify free-tier limits prior to launch. |
| `DEC-012` | Tentative 2027 schedule | Jan–Jul 2027 phased rollout ahead of Apr 2027 US deadline. | Proposed | Planning reference only; adjust after Week 1 results. |
