# Changelog

## v0.1.0 — 2026-12-27 (post-audit remediation + user follow-ups)

### Added / Changed (user follow-ups)
- **WYSIWYG tables in light edit mode**: table blocks render as editable HTML tables (inline bold/italic/strike/code preserved), with `＋行` / `＋列` / `－末行` / `源码` controls; clicking the source button reveals Markdown for raw editing.
- **Book icon** for the "返回阅读" state (edit toggle switches between ✎ and 📖).
- **Settings → Keyboard shortcuts**: all built-in shortcuts listed (open, save, save-copy, toggle toolbar Ctrl+Shift+E, find, bold/italic/link/inline code/code block/image, print, zoom) and user-rebindable; conflict-checked, persisted, reset all/one, synced to menu accelerators.
- **Portable mode data location**: portable/unpacked builds store userData in `MingMarkData/` beside `MingMark.exe` instead of `%APPDATA%\MingMark`; NSIS uninstall removes `%APPDATA%\MingMark` automatically (`deleteAppDataOnUninstall: true`).
- Multi-window/tabs intentionally deferred to the next phase (requires per-window IPC/watcher refactor).

### Fixed (High)
- **Save race (H-1)**: saving now compares the editor content after the IPC returns; edits made while a save is in flight keep `dirty=true` and are not overwritten. Saves are serialized (`saveInFlight`).
- **External-change overwrite (H-2)**: `file:save` accepts `expectedMtimeMs` and returns `CONFLICT` when the file changed on disk. The UI shows a persistent conflict banner with Load external version / Keep mine and overwrite (confirm) / Save a copy; Ctrl+S will not silently overwrite external edits.
- **Mermaid override (H-3)**: user-installed override loading disabled and UI no longer claims an override is active; only bundled Mermaid 13.0.0 is used. `mdengine://` removed from CSP/protocol registration.
- **Export rendering (H-4)**: export forces all Mermaid figures, KaTeX math and code blocks to render (per-diagram timeout + fallback), including for edit-mode content via a hidden render root, without leaving edit mode or losing scroll position.
- **Licensing (H-5)**: `LICENSE`, `legal/**` and aggregated third-party license texts are packaged in `app.asar` and `resources/legal/`; NSIS shows `build/license.txt` (EULA zh-CN); About dialog opens EULA and third-party notices; removed stale `@playwright/test` notice.
- **Math performance (H-6)**: KaTeX is now lazily rendered via IntersectionObserver in the reading view; export still renders all math. Added `scripts/make-large-fixture.mjs` for a 1 MB math benchmark fixture.
- **Public links (H-7)**: GitHub / update links now point to the public `iGenomed/mingmark-releases` repository; README/CHANGELOG expanded.

### Fixed (Medium / Low)
- `mdasset://` roots are cleared when switching documents; explicit `..` segments rejected in image paths.
- Opening another file that fails no longer destroys the current document/editor view.
- Atomic save uses a unique temp file, never falls back to non-atomic direct writes, cleans temp files in `finally`, and reports `FILE_WRITE` on write failures.
- TOC limited to h1–h3, available with 1–2 headings, with IntersectionObserver scroll-spy.
- Reading find builds a combined text index across inline formatting nodes; edit-mode menu Find opens the CodeMirror search panel; search panel phrases localized.
- Live-preview decorations no longer mis-decorate image syntax or backslash escapes.
- Export naming replaces an existing `-YYYY-MM-DD-HH` suffix; PDF always prints on a light theme and waits for fonts/images; standalone HTML gets a CSP meta tag and unresolved `mdasset://` images become placeholders.
- Pandoc test uses explicit `describe.skipIf`; added save/atomic/conflict and lazy-math tests.
- Packaging moved renderer dependencies to `devDependencies` to stop shipping 48 MB of redundant `node_modules`; uninstaller prompts whether to delete `%APPDATA%\MingMark` and cleans stale `UserChoice`/ProgID when owned by MingMark; installer association page is bilingual and unchecked by default.

### Remaining release checks
- Real NSIS install/uninstall on a clean machine; sign installer or document unsigned status.
- Three export save-dialog E2E and offline regression; Playwright E2E in CI.
- 1 MB math/plain-text benchmark re-run on the audit machine and recorded numbers.
- EULA legal review; create public `iGenomed/mingmark-releases` and publish release assets.
