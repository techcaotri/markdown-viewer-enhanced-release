# Markdown Viewer Enhanced

A powerful, feature-rich Markdown viewer with beautiful rendering, interactive diagrams, and professional export to PDF and HTML. It runs as a standalone desktop application on Linux, macOS, and Windows.

Looking for the full walkthrough? Open the **[User Guide](docs/USER_GUIDE.md)** with **Markdown Viewer Enhanced**.

---

## Highlights

- **Tabbed documents** — VS Code-style tabs with drag-to-reorder, pinned and preview tabs, detach-to-window, and full session restore
- **Beautiful Catppuccin themes** — Latte (light) and Mocha (dark), applied everywhere including diagrams and code
- **Rich content** — Mermaid diagrams, PlantUML diagrams, KaTeX math, and syntax highlighting for 100+ languages
- **Powerful search** — Chrome-style in-page search and a sidebar search with context preview and history
- **Interactive image and diagram viewer** — click to open a full-screen overlay with zoom, pan, per-diagram theme, and persistent saved views
- **Export** — self-contained HTML and print-ready PDF with configurable fonts, paper size, margins, and orientation
- **Screen-estate controls** — collapsible menu bar (hamburger fallback) and compact tab density for distraction-free reading

---

## User Interface

A clean three-panel layout: a **Files/Search** sidebar on the left, the rendered document in the center, and an interactive **Outline** (table of contents) on the right. Both sidebars remember their state across sessions.

Dark theme (Mocha):

<img src="./docs/images/mpe_ui_overview_dark.jpg" alt="Dark theme overview" style="width:75%;"/>

Light theme (Latte):

<img src="./docs/images/mpe_ui_overview_light.jpg" alt="Light theme overview" style="width:75%;"/>

---

## Tabbed Documents

Each window hosts multiple documents in a VS Code-style tab bar. Every tab keeps its own scroll position, zoom, sidebar state, and file watcher, so switching is instant. Supports drag-to-reorder, **pinned** tabs, italic **preview** tabs for browsing linked files, detach-to-new-window, and VS Code-style file reuse.

<img src="./docs/images/mpe_ui_tabbed_viewer.jpg" alt="Tabbed document viewer" style="width:75%;"/>

### Screen-Estate Options

Collapse the native menu bar into a hamburger drop-down and switch to compact tab density to reclaim vertical space — ideal for smaller laptop displays.

<img src="./docs/images/mpe_ui_collapsed_menu.jpg" alt="Collapsed menu bar with hamburger" style="width:75%;"/>

---

## Search

**Quick Search (`Ctrl+F`)** — a draggable, Chrome-like bar with live highlighting, match count, and case / whole-word / regex toggles.

<img src="./docs/images/mpe_ui_quicksearch.jpg" alt="Quick search bar" style="width:75%;"/>

**Sidebar Search (`Ctrl+Shift+H`)** — results listed with surrounding context; click any result to jump there. Search history (up to 50 terms) is shared between both modes.

<img src="./docs/images/mpe_ui_sidebar_search.jpg" alt="Sidebar search with context" style="width:75%;"/>

---

## Markdown Viewer Settings

Customize the live preview typography — document font, Mermaid diagram font, outline font, and a global font-size adjustment — with changes applied in real time. Access via **File → Markdown Viewer Settings…**.

<img src="./docs/images/mpe_ui_markdown_viewer_settings.jpg" alt="Markdown viewer settings" style="width:75%;"/>

---

## Image and Diagram Viewer

Click any image, Mermaid diagram, or PlantUML diagram to open a full-screen overlay with smooth zoom (mouse wheel, keys, buttons) and pan. A `</>` **source-code button** on every image, diagram, and media element reveals the original Markdown or HTML used to create it.

<img src="./docs/images/mpe_ui_image_viewer.jpg" alt="Full-screen image and diagram viewer" style="width:75%;"/>

### Per-Diagram Theme and Persistent Saved Views

Toggle an individual diagram between light and dark independently of the document, then **save** your preferred zoom, pan, and theme. A disk indicator marks elements with saved settings, and they restore automatically every time you open them.

Source and save buttons:

<img src="./docs/images/mpe_ui_image_viewer_src_save_btns.jpg" alt="Source code and save buttons" style="width:75%;"/>

Saved theme and zoom restored:

<img src="./docs/images/mpe_ui_image_viewer_saved_theme_zoom.jpg" alt="Saved theme and zoom indicator" style="width:75%;"/>

---

## Export

### HTML

Export to a **self-contained single file** with embedded styles, rendered Mermaid/PlantUML diagrams, typeset math, and preserved syntax highlighting — works fully offline. Configurable via **File → HTML Export Settings…**.

<img src="./docs/images/mpe_ui_export_html.jpg" alt="Export to HTML" style="width:75%;"/>

<img src="./docs/images/mpe_ui_html_export_settings.jpg" alt="HTML export settings" style="width:75%;"/>

### PDF

Export print-ready PDFs with heading bookmarks, a table of contents, vector diagrams, and typeset math. Configure fonts, paper size (Letter, Legal, A0–A6, and more), orientation, and margins via **File → PDF Export Settings…**. Large exports run in the background.

<img src="./docs/images/mpe_ui_export_pdf.jpg" alt="Export to PDF" style="width:75%;"/>

<img src="./docs/images/mpe_ui_pdf_export_settings.jpg" alt="PDF export settings" style="width:75%;"/>

---

## Markdown Features

- **Standard and extended Markdown** — headings, lists, tables (GFM), task lists, strikethrough, footnotes, emoji, abbreviations
- **Flexible image sizing** — `{width=300}`, `{width=50%}`, `{style="…"}`, or `=400x300` URL syntax; formats include PNG, JPG, GIF, WebP, SVG, and more
- **Video and audio** — embed local media with the image syntax (MP4, WebM, MP3, WAV, …) with native controls
- **Mermaid diagrams** — flowcharts, sequence, class, state, ER, Gantt, pie, git graph, mind map, timeline, quadrant, XY, journey — auto-sized by type
- **PlantUML diagrams** — class, sequence, use-case, activity, state, component, deployment, object, JSON/YAML, timing (rendered via the PlantUML server)
- **Math (KaTeX)** — inline `$…$` and block `$$…$$`, including matrices and aligned systems
- **Code blocks** — syntax highlighting for 100+ languages with Catppuccin colors

---

## Installation

| Platform | Package | Launch |
|---|---|---|
| **Linux (Debian/Ubuntu)** | `sudo dpkg -i markdown-viewer-enhanced_*.deb` | `markdown-viewer-enhanced` |
| **Linux (AppImage)** | `chmod +x Markdown-Viewer-Enhanced-*.AppImage` | `./Markdown-Viewer-Enhanced-*.AppImage` |
| **macOS** | Open the `.dmg`, drag to Applications | Applications / Spotlight |
| **Windows** | Run the `.exe` installer | Start Menu |

Download the appropriate package from the releases page.

---

## Getting Started

1. **Launch** the application from your system menu or command line.
2. **Open a Markdown file** — `Ctrl+O`, **File → Open File**, or drag-and-drop a `.md` file onto the window.
3. Browse other files with the **Files** sidebar (left) and navigate headings with the **Outline** (right).

Supported extensions: `.md`, `.markdown`, `.mdown`, `.mkd`, `.mdc`, `.mmd`, `.mermaid`, `.mdx`, `.Rmd`.

---

## Common Keyboard Shortcuts

| Shortcut | Action | | Shortcut | Action |
|---|---|---|---|---|
| `Ctrl+O` | Open file | | `Ctrl+F` | Find in page |
| `Ctrl+T` | New tab | | `Ctrl+Shift+H` | Sidebar search |
| `Ctrl+N` | New window | | `Ctrl+B` | Toggle outline |
| `Ctrl+Tab` | Next tab | | `Ctrl+Shift+F` | Toggle files panel |
| `Ctrl+W` | Close tab | | `Ctrl+Shift+T` | Toggle theme |
| `Ctrl+E` | Export PDF | | `Ctrl++` / `Ctrl+-` | Zoom in / out |
| `Ctrl+Shift+E` | Export HTML | | `Ctrl+0` | Reset zoom |

See the [full shortcuts reference](docs/USER_MANUAL.md#keyboard-shortcuts-reference) for the complete list.

---

## Documentation

- **[User Guide](docs/USER_MANUAL.md)** — complete feature documentation

## Resources

- [Mermaid](https://mermaid.js.org/) · [PlantUML](https://plantuml.com/) · [KaTeX](https://katex.org/docs/supported.html)
