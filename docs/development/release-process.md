# Release Process (Future)

This checklist applies once Swar begins producing software releases.

1. Confirm all phase quality gates and relevant automated/manual tests pass.
2. Complete blind-tester review and screen-reader smoke test for user-facing changes.
3. Run and publish the MTG-AD benchmark report (including weak results and model versions).
4. Re-verify licenses for any newly added/updated models, voices, or dependencies.
5. Update `CHANGELOG.md` and version metadata.
6. Tag release on `main` and publish artifacts via GitHub Releases (and npm/Cloudflare Pages/F-Droid as applicable).
7. Do **not** announce unverified features or legal compliance claims in release notes.
