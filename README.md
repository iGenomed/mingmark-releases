# MingMark · 明阅 — 官方发布 / Official Releases

**简体中文** | [繁體中文](#繁體中文) | [English](#english)

MingMark（明阅）是一款阅读优先、离线可用的桌面 Markdown 阅读器，支持单页实时预览轻编辑，界面简洁现代，开箱即用。

本仓库是 MingMark 的**官方公开发布仓库**：提供安装包、便携版、校验文件、更新日志、许可协议与界面截图。**本仓库不包含应用源代码**，程序源代码位于私有仓库，不对外提供。

## 简体中文

### 简介

MingMark 面向日常阅读与轻量写作：打开即读、需要时随手编辑，无需配置即可获得稳定的排版与导出体验。应用完全离线运行，本地文件与图片不会上传到任何服务器。

### 主要功能

- **打开与阅读**：文件对话框、拖放、命令行与最近文件；GFM 表格、任务列表、脚注、代码高亮、KaTeX 公式与 Mermaid 图表。
- **单页实时预览轻编辑**：格式工具栏、所见即所得表格编辑、可自定义快捷键。
- **阅读辅助**：目录导航、文内查找（支持区分大小写）、阅读位置记忆、亮色 / 深色 / 跟随系统主题。
- **图片支持**：本地相对路径、绝对路径与 Obsidian 图片嵌入；支持选择、粘贴、拖入图片并保存到文档目录（默认 `assets`，可在设置中修改）。
- **导出**：独立 HTML、PDF 与 Word（DOCX，需本机安装 Pandoc；Mermaid 图表以图片形式导出）。
- **界面语言**：简体中文、繁體中文、English。
- **多窗口与可选文件关联**。

### 下载与安装

请在 **Releases** 页面下载最新版本：

- `MingMark-Setup-<版本>-x64.exe`：Windows 每用户安装程序，安装过程可选是否关联 `.md` 文件（默认不勾选）。
- `MingMark-<版本>-portable-x64.zip`：便携版，解压后运行 `MingMark.exe`；设置与数据保存在同级 `MingMarkData` 文件夹。
- `SHA256SUMS.txt`：安装包与便携版的 SHA-256 校验值。

### 系统要求

- Windows 10 / Windows 11（x64）。
- 导出 Word（DOCX）需本机安装 Pandoc 3.x（应用不捆绑 Pandoc）。
- 当前构建未进行代码签名，Windows SmartScreen 可能显示提示，请核对 SHA-256 后运行。

### 许可

MingMark 为专有软件：所有非商业用途免费；商业用途需取得付费商业授权。详见 [`LICENSE`](LICENSE)、[`legal/EULA.zh-CN.md`](legal/EULA.zh-CN.md)（以简体中文为准）、[`legal/EULA.zh-TW.md`](legal/EULA.zh-TW.md)、[`legal/EULA.en.md`](legal/EULA.en.md) 与 [`legal/COMMERCIAL-LICENSE.zh-CN.md`](legal/COMMERCIAL-LICENSE.zh-CN.md)。

### 关于 Release 页面的 “Source code (zip / tar.gz)”

GitHub 会为公开仓库的 tag 自动生成源代码归档。本仓库的归档仅包含公开的 README、CHANGELOG、许可协议、法务文本与界面截图，**不包含 MingMark 程序的任何源代码**。

### 联系方式

商务授权与问题反馈：`igenomed@outlook.com`

---

## 繁體中文

MingMark（明閱）是一款閱讀優先、離線可用的桌面 Markdown 閱讀器，支援單頁即時預覽輕編輯，介面簡潔現代，開箱即用。

本倉庫是 MingMark 的**官方公開發佈倉庫**：提供安裝包、可攜版、校驗檔案、更新日誌、授權條款與介面截圖。**本倉庫不包含應用程式原始碼**，程式原始碼位於私有倉庫，不對外提供。

### 主要功能

- **開啟與閱讀**：檔案對話框、拖放、命令列與最近檔案；GFM 表格、工作清單、註腳、程式碼醒目提示、KaTeX 公式與 Mermaid 圖表。
- **單頁即時預覽輕編輯**：格式工具列、所見即所得表格編輯、可自訂快捷鍵。
- **閱讀輔助**：目錄導覽、文內尋找（支援區分大小寫）、閱讀位置記憶、淺色 / 深色 / 跟隨系統主題。
- **圖片支援**：本機相對路徑、絕對路徑與 Obsidian 圖片嵌入；支援選擇、貼上、拖入圖片並儲存到文件目錄（預設 `assets`，可在設定中修改）。
- **匯出**：獨立 HTML、PDF 與 Word（DOCX，需本機安裝 Pandoc；Mermaid 圖表以圖片形式匯出）。
- **介面語言**：简体中文、繁體中文、English。
- **多視窗與選用檔案關聯**。

### 下載與安裝

請在 **Releases** 頁面下載最新版本：

- `MingMark-Setup-<版本>-x64.exe`：Windows 每使用者安裝程式，安裝過程可選是否關聯 `.md` 檔案（預設不勾選）。
- `MingMark-<版本>-portable-x64.zip`：可攜版，解壓後執行 `MingMark.exe`；設定與資料儲存在同層 `MingMarkData` 資料夾。
- `SHA256SUMS.txt`：安裝包與可攜版的 SHA-256 校驗值。

### 系統需求

- Windows 10 / Windows 11（x64）。
- 匯出 Word（DOCX）需本機安裝 Pandoc 3.x（應用程式不內附 Pandoc）。
- 目前版本未進行程式碼簽署，Windows SmartScreen 可能顯示提示，請核對 SHA-256 後執行。

### 授權

MingMark 為專有軟體：所有非商業用途免費；商業用途需取得付費商業授權。詳見 [`LICENSE`](LICENSE)、[`legal/EULA.zh-TW.md`](legal/EULA.zh-TW.md) 與 [`legal/COMMERCIAL-LICENSE.zh-CN.md`](legal/COMMERCIAL-LICENSE.zh-CN.md)。

### 關於 Release 頁面的 “Source code (zip / tar.gz)”

GitHub 會為公開倉庫的 tag 自動產生原始碼封存檔。本倉庫的封存檔僅包含公開的 README、CHANGELOG、授權條款、法務文字與介面截圖，**不包含 MingMark 程式的任何原始碼**。

### 聯絡方式

商務授權與問題回報：`igenomed@outlook.com`

---

## English

MingMark is a reading-first, offline desktop Markdown reader with single-page live-preview light editing, clean modern typography, and a ready-to-use experience out of the box.

This repository is the **official public release channel** for MingMark: installers, portable builds, checksums, changelog, license documents and screenshots. **It does not contain application source code**; the source code is kept in a private repository and is not distributed.

### Features

- **Open and read**: file dialog, drag and drop, command line and recent files; GFM tables, task lists, footnotes, syntax highlighting, KaTeX math and Mermaid diagrams.
- **Single-page live-preview light editing**: formatting toolbar, WYSIWYG table editing, customizable keyboard shortcuts.
- **Reading aids**: table of contents, in-page find (with match case), reading position memory, light / dark / system theme.
- **Images**: local relative paths, absolute paths and Obsidian embeds; pick, paste or drop images and save them into the document folder (default `assets`, configurable in Settings).
- **Export**: standalone HTML, PDF and Word (DOCX; requires a local Pandoc installation; Mermaid diagrams are exported as images).
- **Interface languages**: Simplified Chinese, Traditional Chinese and English.
- **Multiple windows and optional file association**.

### Download and install

Get the latest version from the **Releases** page:

- `MingMark-Setup-<version>-x64.exe`: per-user Windows installer; `.md` file association is optional and unchecked by default.
- `MingMark-<version>-portable-x64.zip`: portable build — extract and run `MingMark.exe`; settings and data stay in the `MingMarkData` folder next to the executable.
- `SHA256SUMS.txt`: SHA-256 checksums for the installer and portable zip.

### Requirements

- Windows 10 / Windows 11 (x64).
- Word (DOCX) export requires a local Pandoc 3.x installation (Pandoc is not bundled).
- The current build is not code-signed; Windows SmartScreen may show a warning. Verify the SHA-256 before running.

### License

MingMark is proprietary software: free for all noncommercial uses; commercial use requires a paid commercial license. See [`LICENSE`](LICENSE), [`legal/EULA.en.md`](legal/EULA.en.md) and [`legal/COMMERCIAL-LICENSE.en.md`](legal/COMMERCIAL-LICENSE.en.md).

### About the “Source code (zip / tar.gz)” archives

GitHub automatically generates source archives for tags in public repositories. For this repository they contain only the public README, CHANGELOG, license/legal texts and screenshots — **no MingMark application source code is included**.

### Contact

Licensing and support: `igenomed@outlook.com`

---

Copyright © 2026 iGenomed. All rights reserved.
