# Coding Standards (Proposed)

No code exists yet. These standards guide future implementation once approved:

- **Primary candidate language:** TypeScript (strict mode) for shared core, adapters, and UI.
- **Formatting & style:** Consistent `.editorconfig` (UTF-8, LF, 2-space indent); enforce linter/formatter when toolchain is chosen.
- **Modularity:** Keep shared core free of UI, DOM, OS, or vendor SDK imports.
- **Explicit errors:** Use typed error categories from the adapter spec; never swallow errors silently.
- **Security hygiene:** Validate external inputs (metadata, drafts, filenames), avoid shell string interpolation, and never log API keys.
- **Accessibility:** Semantic HTML, labeled controls, keyboard operability, and live-region discipline from day one.
