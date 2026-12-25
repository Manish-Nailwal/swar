# Release Strategy

- **Versioning (future):** Semantic Versioning (`MAJOR.MINOR.PATCH`), starting at `0.x` during early CLI/web beta and `1.0.0` only after passing [Release Quality Gates](../quality/release-quality-gates.md).
- **Distribution channels (planned):**
  - **CLI:** GitHub Releases and (after checking package name availability) npm.
  - **Web:** Cloudflare Pages (static deployment).
  - **Desktop:** GitHub Releases (note code-signing cost considerations).
  - **Android:** GitHub Releases and F-Droid first (Google Play requires registration fee).
- **Transparency:** Every release publishes its MTG-AD evaluation report, known limitations, and updated model license status.
- **Current state:** No versions or releases have been published.
