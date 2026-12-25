# Hosting and Infrastructure

Version 1.0 is designed to run with **no application server** and **near-zero launch cost**.

| Service | Reported Free Limits (Dec 2026) | Intended Role | Notes / Caveats |
| --- | --- | --- | --- |
| [Cloudflare Pages](https://developers.cloudflare.com/pages/platform/limits/) | 500 builds/mo, 20,000 files, 25 MiB/file | Host the static web app | Re-verify limits before launch. |
| Hugging Face | Public model hosting | Serve model weights (too large for Pages) | Browser caches weights after consent; limits need check. |
| GitHub | Public repo, releases, Actions | Code, CLI/desktop downloads, automated tests | Limits need check. |
| [Cloudflare Workers AI](https://dev.to/sungwoo_lee_e0f26be4a29fd/cloudflare-workers-ai-10000-free-neurons-a-day-then-0011-4d93) | 10,000 units/day (~USD 0.11) | At most a single short demo clip | Cannot serve real user workloads. |
| [Render](https://render.com/docs/free) | 750 hrs/mo; sleeps after 15 min idle | Not used for core processing (optional later extras) | ~1 min cold start, ephemeral disk, free DB expires in 30 days, unstated RAM/CPU. |

## Sustainability Rules

- Keep everything running on the user's device **free for good**.
- Do not offer free hosted GPU processing beyond a short demo clip.
- If optional hosted processing is ever added later, use **prepaid credit only** with a hard spending cap on the AI provider account.
