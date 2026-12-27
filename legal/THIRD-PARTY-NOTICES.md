# Third-Party Notices / 第三方组件声明

MingMark / 明阅 itself is proprietary software licensed under the MingMark EULA (`legal/EULA.zh-CN.md`). The Software incorporates or is built with the third-party components listed below, each governed by its own license. Nothing in the MingMark EULA limits your rights under those licenses.

> 本清单按 2026-12-27 审计整改后的实际依赖核对。**完整许可证原文**汇总在 `legal/third-party/LICENSES.txt`，随安装包与便携包分发（`resources/legal/` 与 `app.asar/legal/`）。若本清单与组件自身许可证冲突，以组件许可证为准。

## Bundled runtime / renderer components

| Component | Version | License | Copyright / project | Used for |
|---|---|---|---|---|
| Electron | 45.8.2 | MIT | Electron contributors / OpenJS Foundation | Desktop runtime (Chromium/Node notices are included in the Electron distribution) |
| marked | 18.4.4 | MIT | Christopher Jeffrey and contributors | Markdown parsing |
| marked-footnote | 1.4.0 | MIT | marked-footnote contributors | Footnote syntax |
| highlight.js | 11.13.0 | BSD-3-Clause | Ivan Sagalaev and contributors | Syntax highlighting |
| KaTeX | 0.19.1 | MIT (fonts: SIL OFL 1.1 as noted by KaTeX) | Khan Academy and contributors | Math typesetting (fonts bundled offline) |
| Mermaid | 13.0.0 | MIT | Mermaid contributors | Diagram rendering (bundled build only; user overrides disabled) |
| DOMPurify | 3.5.2 | MPL-2.0 OR Apache-2.0 | Cure53 and contributors | HTML sanitization. This project elects **Apache-2.0** |
| CodeMirror (`@codemirror/state`, `view`, `commands`, `search`, `language`, `lang-markdown`) and `@lezer/highlight` | 6.x / 1.x (locked in `package-lock.json`) | MIT | Marijn Haverbeke and contributors | Single-page live-preview editor |

## Build / test tools (not shipped in the app runtime)

| Component | Version | License | Used for |
|---|---|---|---|
| Vite | 8.4.6 | MIT | Renderer bundling |
| Vitest | 5.1.2 | MIT | Unit tests |
| jsdom | 31.3.0 | MIT | Unit-test DOM environment |
| electron-builder | 26.18.0 | MIT | Windows packaging |

## External tools NOT distributed with MingMark

| Tool | License | Relationship |
|---|---|---|
| Pandoc | GPL-2.0-or-later | Optional external program for Word (.docx) export. **Not bundled, linked, modified or distributed** by MingMark; if the user installs it separately, it is governed by its own license. |

## Notes

- No GPL/AGPL/LGPL code is statically or dynamically linked into the MingMark binary. Pandoc is invoked only as a separate optional executable if the user installs it.
- Electron's own `LICENSE` and Chromium-related notices are included in the shipped `legal/third-party/` bundle when present in the installed Electron package.
- Mermaid user-installed overrides were disabled after the 2026-12-27 audit; only the bundled Mermaid build is loaded.
- Renderer dependencies are bundled by Vite into `dist/renderer`; `node_modules` is not required inside the packaged app.
