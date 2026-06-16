# Markdown Preview Enhanced - Desktop Application User Guide

A comprehensive guide for using the Markdown Preview Enhanced desktop application.

For Neovim plugin documentation, see the [Neovim Plugin User Guide](NEOVIM_USER_GUIDE.md).

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [User Interface Overview](#user-interface-overview)
5. [Tabbed Documents](#tabbed-documents)
6. [Screen-Estate Options](#screen-estate-options)
7. [Opening Files](#opening-files)
8. [Navigation](#navigation)
9. [Search](#search)
10. [Zoom Controls](#zoom-controls)
11. [Theme Switching](#theme-switching)
12. [Markdown Viewer Settings](#markdown-viewer-settings)
13. [Image and Diagram Viewer](#image-and-diagram-viewer)
14. [Export](#export)
15. [Markdown Features](#markdown-features)
16. [Keyboard Shortcuts Reference](#keyboard-shortcuts-reference)
17. [Troubleshooting](#troubleshooting)
18. [Appendix](#appendix)

---

## Introduction

Markdown Preview Enhanced is a powerful, feature-rich Markdown viewer that provides:

- **Tabbed Documents (v2.0)**: VS Code-style tabs with drag-to-reorder, pinned/preview tabs, and detach-to-window
- **Screen-Estate Controls**: Collapsible native menu bar (with hamburger drop-down fallback) and a compact tab density mode
- **Beautiful Rendering**: See your Markdown rendered with professional styling
- **Dual Platform Support**: Use as a standalone desktop application or [Neovim plugin](NEOVIM_USER_GUIDE.md)
- **Beautiful Themes**: Catppuccin Latte (light) and Mocha (dark) themes
- **Rich Content**: Support for Mermaid diagrams, PlantUML diagrams, KaTeX math, and syntax-highlighted code
- **Interactive Viewer**: Click on images and diagrams to view them with zoom, pan, and persistent zoom levels
- **Export Options**: Export to HTML or PDF formats

---

## Installation

### Linux (Debian/Ubuntu)

1. Download the `.deb` package from the releases page
2. Install using:
   ```bash
   sudo dpkg -i markdown-preview-enhanced_*.deb
   ```
3. Launch from your application menu or run:
   ```bash
   markdown-preview-enhanced
   ```

### Linux (AppImage)

1. Download the `.AppImage` file
2. Make it executable:
   ```bash
   chmod +x Markdown-Preview-Enhanced-*.AppImage
   ```
3. Run the application:
   ```bash
   ./Markdown-Preview-Enhanced-*.AppImage
   ```

### macOS

1. Download the `.dmg` file
2. Open the DMG and drag the application to Applications folder
3. Launch from Applications or Spotlight

### Windows

1. Download the `.exe` installer
2. Run the installer and follow the prompts
3. Launch from Start Menu

---

## Getting Started

### Quick Start

1. **Launch the application** from your system menu or command line
2. **Open a Markdown file** using:
   - `Ctrl+O` (or `Cmd+O` on macOS)
   - File menu > Open File
   - Drag and drop a `.md` file onto the window
3. Your Markdown will be rendered in the main panel
4. Use the **Outline** panel (right) to navigate by headings
5. Use the **Files** panel (left) to browse other Markdown files

---

## User Interface Overview

The application features a clean, three-panel layout:

Dark theme
<img src="./images/mpe_ui_overview_dark.jpg" alt="drawing" style="width:75%;"/>

Light theme
<img src="./images/mpe_ui_overview_light.jpg" alt="drawing" style="width:75%;"/>

### Toolbar Components

| Element | Description |
|---------|-------------|
| **Files Toggle** | Show/hide the files sidebar |
| **File Name** | Current file name with connection indicator |
| **Export Progress** | Shows when export is running in background |
| **Zoom Controls** | `-` (out), `%` (level), `+` (in), `R` (reset) |
| **Theme Toggle** | Switch between light and dark themes |


### Files Sidebar (Left Panel)

The left sidebar has two tabs:

- **Files Tab**: Browse Markdown files in the current directory
  - Files are sorted by modification time (most recent first)
  - Click any file to open it
  - Shows file icons based on extension

- **Search Tab**: Search within the current document
  - Shows search results with context
  - Click any result to jump to that location

### Outline Sidebar (Right Panel)

- Interactive Table of Contents generated from headings (H1-H6)
- Click any heading to instantly scroll to that section
- Current section is highlighted as you scroll
- Indentation shows heading hierarchy

### Sidebar Visibility and Persistence

Both sidebars remember their open/closed state between application sessions:

**Toggling Sidebars**:
- **Files Sidebar**: Click the folder icon in the toolbar, or press `Ctrl+Shift+F`
- **Outline Sidebar**: Click the **Outline** button at the bottom-right, or press `Ctrl+B`

**State Persistence**:
- When you close the application, your sidebar configuration is automatically saved
- On next launch, sidebars will be in the same state (open or closed) as when you last exited
- Sidebar widths are also preserved

**Default States**:
- Files Sidebar: Open by default on first launch
- Outline Sidebar: Collapsed by default on first launch

---

## Tabbed Documents

Each window hosts multiple documents in a VS Code-style tab bar at the top. Every tab keeps its own scroll position, zoom level, sidebar visibility, search state, and file watcher, so switching tabs is instant and side-effect free.

<img src="./images/mpe_ui_tabbed_viewer.jpg" alt="drawing" style="width:75%;"/>

### Tab Anatomy

The tab bar sits directly under the native menu bar (when visible) and above the document area. From left to right:

- **Hamburger drop-down** (only when the menu bar is collapsed; see [Screen-Estate Options](#screen-estate-options))
- **Tabs** — one per open document, ordered left-to-right
- **`+` button** — open a new empty tab

### Opening Tabs

| Action | Result |
|--------|--------|
| `Ctrl+T` (`Cmd+T`) | Open a new empty tab in the active window |
| Click the `+` button | Open a new empty tab in the active window |
| File → Open File (`Ctrl+O`) | Open the chosen file as a new tab in the active window |
| Drag a `.md` file onto the window | Open as a new tab in the active window |
| Click a Markdown link inside the preview | Open the linked file as a new tab in the active window |
| Launch the application with a file argument | Open the file in a new tab |
| Open a file from the OS (file association, `open` command) | Reuse the existing tab if already open; otherwise add a tab |
| `Ctrl+N` (`Cmd+N`) | Open a new **window** (each window has its own tab bar) |

### File-Reuse Behavior (VS Code Style)

If the file you open is already showing in any tab of any window, that tab is **focused** instead of opening a duplicate. Reuse is case-insensitive on macOS and Windows.

### Switching Tabs

| Shortcut | Action |
|----------|--------|
| Click a tab | Activate it |
| `Ctrl+Tab` | Next tab |
| `Ctrl+Shift+Tab` | Previous tab |

### Closing Tabs

| Action | Result |
|--------|--------|
| Click the `×` on a tab | Close that tab |
| Middle-click a tab | Close that tab |
| `Ctrl+W` (`Cmd+W`) | Close the active tab; closes the window if it was the last tab |
| `Ctrl+Shift+W` (`Cmd+Shift+W`) | Close the entire window |

The `×` is hidden for pinned tabs.

### Drag to Reorder

Click and drag any tab to reorder. A blue indicator line shows where it will land. Drag respects pinned tabs (pinned tabs stay sticky on the left).

### Right-Click Context Menu

Right-click any tab to access:

| Item | Action |
|------|--------|
| **Pin / Unpin** | Toggle pin state (see Pinned Tabs below) |
| **Close** | Close this tab |
| **Close Others** | Close every tab except this one |
| **Close All** | Close every tab in this window |
| **Move to New Window** | Detach this tab to its own window |

### Pinned Tabs

Pinned tabs:
- Stay at the **left** of the tab bar and never reorder past unpinned tabs
- Shrink to an **icon-only** view to save space
- Hide their `×` close button — you must unpin (or explicitly close via the menu) to close them
- Survive across application restarts

Use **File → Pin Tab** or right-click → **Pin** to pin the active tab.

### Preview Tabs (Single-Click Preview)

When a tab is opened indirectly (for example by clicking a Markdown link inside the preview), it opens as a **preview tab**: its label is shown in *italic*. The preview slot is special — opening another file via the same indirect path **replaces** the preview tab instead of adding a new one. This keeps the tab bar from filling up when browsing through linked documents.

A preview tab becomes a permanent tab when you:
- **Double-click** the tab, or
- **Re-open the same file** explicitly, or
- **Edit** the file (any change promotes it)

### Detach to New Window

To pull a tab out of its window:

- Right-click the tab → **Move to New Window**, or
- File menu → **Move Tab to New Window**

A fresh window opens with that file as its first tab; the source tab is closed.

### Multi-Window Behavior

You can have multiple windows open simultaneously, each with its own independent tab bar. File-open routing always targets the **focused** window: a newly-opened file becomes a tab in whichever window is currently active.

### Session Persistence

When you quit, the application records:
- Every window's bounds (size + position)
- Every tab in each window (file path, pinned state, preview state)
- The active tab in each window

On next launch, all windows and tabs are restored to their previous state.

### Menu Reference (File / Go)

| Menu Item | Shortcut |
|-----------|----------|
| File → **New Tab** | `Ctrl+T` (`Cmd+T`) |
| File → **New Window** | `Ctrl+N` (`Cmd+N`) → `Ctrl+Shift+N` |
| File → **Pin Tab** | (no default shortcut) |
| File → **Move Tab to New Window** | (no default shortcut) |
| File → **Close Tab** | `Ctrl+W` (`Cmd+W`) |
| File → **Close Window** | `Ctrl+Shift+W` (`Cmd+Shift+W`) |
| Go → **Next Tab** | `Ctrl+Tab` |
| Go → **Previous Tab** | `Ctrl+Shift+Tab` |

---

## Screen-Estate Options

Two View-menu toggles reclaim vertical pixels for the document. Both states are persisted across application restarts.

<img src="./images/mpe_ui_collapsed_menu.jpg" alt="drawing" style="width:75%;"/>

### Collapse Menu Bar

Hides the native menu bar (Windows / Linux only — macOS has a global system menu bar that this control cannot affect, so the menu item is hidden on macOS).

**Toggle**: View → **Collapse Menu Bar** (`Ctrl+Shift+M`) — a checkbox that reflects current state (checked = collapsed).

When collapsed, the **full application menu remains reachable** through a hamburger button (☰) that appears at the left end of the tab bar. Clicking it pops up the entire menu (File / Edit / View / Go / Help) as a dropdown anchored to the button. This mirrors the JetBrains IDE pattern (CLion, IntelliJ) — no menu items are lost, only the always-on bar is hidden.

| State | Hamburger Visible? | Vertical Space Saved |
|-------|--------------------|----------------------|
| Menu bar shown (default) | No | 0 |
| Menu bar collapsed | Yes (left of tab bar) | ~22 px on Windows/Linux |

Re-enabling **View → Collapse Menu Bar** from inside the hamburger dropdown restores the native bar and hides the hamburger.

### Compact Tabs

Switches the tab bar between two density tiers.

**Toggle**: View → **Compact Tabs** (`Ctrl+Alt+C`) — a checkbox that reflects current state (checked = compact).

| Aspect | Normal | Compact |
|--------|--------|---------|
| Tab bar height | 36 px | 28 px |
| Tab font size | 12 px | 11 px |
| Tab min / max width | 110 / 220 px | 80 / 180 px |
| Pinned tab width | 40 px | 30 px |
| Action button (`+`, hamburger) size | 28 px | 22 px |
| Icon sizes | 14 px | 12–14 px |

Switching density is a pure CSS class toggle — no flicker, no DOM rebuild. The active document automatically reflows to use the freed pixels.

### Combining Both

With both toggles enabled (and on Windows / Linux) the application reclaims roughly **30 px** of vertical space compared to the defaults — useful on smaller laptop displays or for distraction-free reading.

---

## Opening Files

There are multiple ways to open Markdown files. Every method below opens the file **as a new tab in the active window** (unless the file is already open somewhere — then that tab is focused). See [Tabbed Documents](#tabbed-documents) for the tab model.

### 1. Using the File Menu

- Click **File** > **Open File**
- Or press `Ctrl+O` (`Cmd+O` on macOS)
- Navigate to your Markdown file and select it

### 2. Drag and Drop

Simply drag a Markdown file from your file manager and drop it onto the application window. The file opens as a new tab in that window.

### 3. Open Recent File

- Press `Ctrl+Shift+O` to quickly open the most recently viewed file
- Or use **File** > **Open Recent** to see the full list

### 4. Using the Files Sidebar

1. Open a file first to set the working directory
2. Use the Files sidebar to browse and open other Markdown files in the same directory
3. Click any file to open it

### Supported File Extensions

| Extension | Description |
|-----------|-------------|
| `.md`, `.markdown` | Standard Markdown |
| `.mdown`, `.mkd` | Standard Markdown (alternate) |
| `.mdc` | Markdown Components |
| `.mmd` | MultiMarkdown |
| `.mermaid` | Mermaid diagram files |
| `.mdx` | MDX (Markdown + JSX) |
| `.Rmd`, `.rmd` | R Markdown |

---

## Navigation

### Document Navigation

| Shortcut | Action |
|----------|--------|
| `Home` | Jump to beginning of document |
| `End` | Jump to end of document |
| `Ctrl+Up` | Jump to previous heading |
| `Ctrl+Down` | Jump to next heading |
| `Page Up` / `Page Down` | Scroll by page |
| Mouse Scroll | Smooth scrolling |

### Using the Outline (Table of Contents)

1. Click the **Outline** button or press `Ctrl+B` to show the outline
2. The outline displays all headings (H1-H6) in your document
3. Click any heading to instantly scroll to that section
4. The current section is highlighted as you scroll
5. Resize the outline panel by dragging its left edge

### Using the Files Sidebar

1. Press `Ctrl+Shift+F` or click the folder icon to show the files panel
2. Browse Markdown files in the current directory
3. Click any file to open it
4. Files are sorted with most recently modified first

---

## Search

The application provides two search modes:

### Quick Search Bar (Ctrl+F)

<img src="./images/mpe_ui_quicksearch.jpg" alt="drawing" style="width:75%;"/>

A Chrome-like search bar appears at the top of the document:

1. Press `Ctrl+F` to open the search bar
2. Type your search term
3. Matches are highlighted in yellow in the document
4. Current match is highlighted in orange
5. Use the navigation buttons or shortcuts to move between matches

| Shortcut | Action |
|----------|--------|
| `Enter` or `F3` or `Ctrl+G` | Go to next match |
| `Shift+Enter` or `Ctrl+Shift+G` | Go to previous match |
| `Escape` | Close search bar |

**Search Options** (toggle buttons):

| Button | Shortcut | Description |
|--------|----------|-------------|
| **Aa** | `Alt+C` | Case sensitive search |
| **Ab\|** | `Alt+W` | Whole word match only |
| **.\*** | `Alt+R` | Use regular expressions |

**Search Bar Features**:
- Draggable: Drag the handle on the left to reposition
- Match count: Shows "X of Y" matches
- Persists search term when reopened

### Sidebar Search (Ctrl+Shift+H)

<img src="./images/mpe_ui_sidebar_search.jpg" alt="drawing" style="width:75%;"/>

For searching with context preview:

1. Press `Ctrl+Shift+H` or click the **Search** tab in the left sidebar
2. Type your search term
3. Results appear as a list with surrounding context (text before and after the match)
4. Click any result to jump to that location in the document
5. The same search options (case, word, regex) are available

### Search History

The application remembers your recent search terms (up to 50) and provides a convenient dropdown to quickly access them.

**Accessing Search History**:
1. Click on any search input field (main search bar or sidebar search)
2. A dropdown appears showing your recent search terms
3. Click any term to instantly search for it
4. The most recent searches appear at the top

**Keyboard Navigation**:

| Key | Action |
|-----|--------|
| `Arrow Down` | Move to next item in history |
| `Arrow Up` | Move to previous item in history |
| `Enter` | Select highlighted item and search |
| `Escape` | Close the dropdown |

**Managing Search History**:
- **Delete individual items**: Hover over a term and click the **X** button to remove it
- **Clear all history**: Click the **Clear All** button in the dropdown header

**Note**: Search history is shared between the main search bar and sidebar search, so terms searched in either location appear in both dropdowns.

---

## Zoom Controls

Control the document zoom level to make content larger or smaller.

### Toolbar Buttons

| Button | Description |
|--------|-------------|
| **-** | Zoom out (decrease zoom) |
| **%** | Current zoom level display (e.g., "100%") |
| **+** | Zoom in (increase zoom) |
| **Reset** | Reset to 100% |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl++` or `Ctrl+=` | Zoom in |
| `Ctrl+-` | Zoom out |
| `Ctrl+0` | Reset zoom to 100% |

### Zoom Behavior

- **Affects all content**: Text, images, diagrams, code blocks
- **Preserved when switching files**: Zoom level stays the same
- **Saved on exit**: Zoom level is restored on next application launch
- **Zoom range**: 25% to 300%
- **Zoom step**: 10% per click or keystroke

---

## Theme Switching

The application supports two beautiful Catppuccin themes:

| Theme | Description | Best For |
|-------|-------------|----------|
| **Latte** (Light) | Warm, gentle colors | Daylight use, bright environments |
| **Mocha** (Dark) | Rich, comfortable colors | Low-light use, reduced eye strain |

### Switching Themes

1. Click the theme toggle button in the toolbar
2. Or press `Ctrl+Shift+T`

### Theme Persistence

- Theme preference is automatically saved
- Restored on next application launch
- Applied immediately without flickering

### Theme Coverage

Both themes apply to:
- Document background and text
- Code syntax highlighting (Catppuccin colors)
- Mermaid diagrams
- PlantUML diagrams
- UI elements (sidebars, toolbar, search)
- Scrollbars and borders

---

## Markdown Viewer Settings

Customize the typography and appearance of the live preview. Access via **File** > **Markdown Viewer Settings...**.

<img src="./images/mpe_ui_markdown_viewer_settings.jpg" alt="drawing" style="width:75%;"/>

### Available Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Document Font Family** | Main font for document text in the preview | System default sans-serif |
| **Mermaid Font Family** | Font used in Mermaid diagrams | Trebuchet MS, Verdana, Arial |
| **Outline Font Family** | Font for the Outline sidebar (Table of Contents) | System default sans-serif |
| **Font Size Adjustment** | Adjust font size for both document and outline (-10 to +20) | 0 (no adjustment) |

### How to Configure Markdown Viewer Settings

1. Go to **File** > **Markdown Viewer Settings...**
2. Adjust settings as needed:
   - **Document Font Family**: Select from a comprehensive list of system fonts
   - **Mermaid Font Family**: Choose font specifically for Mermaid diagrams
   - **Outline Font Family**: Set a different font for the right sidebar outline
   - **Font Size Adjustment**: Use slider or input to adjust size (-10 to +20 points)
3. Click **Save** to apply settings (or `Ctrl+Enter`)
4. Click **Reset to Defaults** to restore default values
5. Press `Escape` or click **Cancel** to discard changes

### Real-Time Preview

- Settings are applied **immediately** to the live preview as you make changes
- You can see the effect of font changes in real-time before saving
- The Outline sidebar updates dynamically when you change its font settings

### Settings Persistence

- Settings are saved automatically when you click Save
- Applied to the current and all future preview sessions
- Stored per application, not per document
- Settings persist across application restarts

### Difference from Export Settings

| Feature | Markdown Viewer Settings | Export Settings |
|---------|-------------------------|-----------------|
| **Purpose** | Live preview appearance | Exported file appearance |
| **Scope** | Current viewing session | Generated HTML/PDF files |
| **Background Color** | Not included (use theme) | Configurable |
| **Paper Size/Margins** | Not applicable | PDF only |

**Tips**:
- Use **Markdown Viewer Settings** to customize how you view documents day-to-day
- Use **Export Settings** to customize how exported files appear to others
- Both can have different font settings - your viewing preference doesn't affect exports

---

## Image and Diagram Viewer

Click on any image, Mermaid diagram, or PlantUML diagram to open it in a full-screen overlay viewer with advanced zoom and pan capabilities.

### Source Code Button

All images, diagrams, audio, and video elements display a **source code button** (`</>`) in the top-left corner. This button reveals the original source code used to create the element.

**How to Use**:

1. Hover over any image, diagram, audio, or video element
2. Click the `</>` button in the top-left corner
3. An expandable panel shows the original source code
4. Click the button again or click outside to close the panel

**What the Panel Shows**:

| Element Type | Source Format | Example |
|-------------|---------------|---------|
| Markdown image | Markdown syntax | `![Alt text](image.jpg){width=300}` |
| HTML image | HTML tag | `<img src="image.jpg" style="width:75%"/>` |
| Mermaid diagram | Mermaid code | `graph TD; A-->B;` |
| PlantUML diagram | PlantUML code | `@startuml ... @enduml` |
| Markdown audio/video | Markdown syntax | `![Audio](audio.mp3){width=400}` |
| HTML audio/video | HTML tag | `<audio src="audio.mp3" controls>` |

The panel header indicates the format: **markdown**, **html**, **mermaid**, or **plantuml**.

**Saved State Indicator**:

A **💾** (disk) icon appears next to the source code button when an image or diagram has saved zoom level or theme preferences. This indicates that opening the element in the overlay viewer will restore your previously saved settings.

<img src="./images/mpe_ui_image_viewer_src_save_btns.jpg" alt="drawing" style="width:75%;"/>

### Opening the Viewer

- **Click** on any image or diagram in the document
- The viewer opens as a full-screen overlay
- Press `Escape` or click the **X** button to close

<img src="./images/mpe_ui_image_viewer.jpg" alt="drawing" style="width:75%;"/>

### Viewer Controls

The control bar appears at the top of the overlay:

| Button | Description |
|--------|-------------|
| **-** | Zoom out |
| **+** | Zoom in |
| **100%** | Reset to actual size (100% zoom) |
| **Fit** | Fit image to viewport width |
| **◐** (Theme) | Toggle theme for this diagram (light/dark) |
| **💾** (Save) | Save current zoom and theme for this image |
| **🗑️** (Clear) | Clear saved zoom and theme (appears when saved) |
| **X** | Close the viewer |

### Zoom Controls

| Input | Action |
|-------|--------|
| **Mouse scroll** | Zoom in/out (3% per scroll tick) |
| **Ctrl + scroll** | Fast zoom (9% per scroll tick) |
| **+** or **=** key | Zoom in |
| **-** key | Zoom out |
| **0** or **1** key | Fit to viewport width |

### Pan Controls

| Input | Action |
|-------|--------|
| **Click and drag** | Pan the image when zoomed in |
| **Arrow keys** | Pan in the corresponding direction |

### Zoom Levels Explained

| Zoom Mode | Description |
|-----------|-------------|
| **Displayed Size** | Content opens at the same size as shown in the main viewer |
| **Styled Size** | Images with custom sizing (e.g., `{width=300}`) open at their styled size |
| **Custom Zoom** | Any zoom level you set manually |

**Default Behavior**:
- **All content**: Opens at the same size as displayed in the main viewer for consistency
- **Diagrams** (Mermaid, PlantUML): Match the main viewer's displayed size (may be scaled by CSS)
- **Images with custom styles**: Match the main viewer's displayed size, respecting your `{width=X}` or `{style="..."}` attributes
- **Standard images**: Open at natural size if displayed at natural size in main viewer

### Per-Diagram Theme Toggle

The overlay viewer allows you to toggle the theme for individual diagrams independently of the document theme. This is useful when:

- You have a dark-themed document but want to view a specific diagram in light theme for better visibility
- You want to see how a diagram looks in a different theme before exporting
- Some diagrams are more readable in a specific theme

**How to Toggle Theme**:

1. Open the diagram in the overlay viewer
2. Click the theme button (**◐**) or press **T**
3. The diagram re-renders with the new theme (☀️ for light, 🌙 for dark)
4. The theme change is temporary unless you save it

**Hint**: The overlay shows a hint at the bottom: "Click ☀️/🌙 to toggle theme"

<img src="./images/mpe_ui_image_viewer_saved_theme_zoom.jpg" alt="drawing" style="width:75%;"/>

### Persistent Zoom and Theme Feature

The viewer can remember your preferred zoom level and theme for each image/diagram, so you don't have to adjust them every time you view the same content.

<img src="./images/mpe_ui_image_viewer_apply_theme_zoom.jpg" alt="drawing" style="width:75%;"/>

#### Saving Your Preferred View

1. Open an image or diagram by clicking on it
2. Adjust the zoom and pan to your preferred view
3. Optionally toggle the theme using **T** or the theme button
4. Click the **Save** button (💾 disk icon)
5. The button turns green to indicate the settings are saved

#### What Gets Saved

When you click Save, the following are persisted:
- **Zoom level**: Your current zoom percentage
- **Pan position**: Where you've panned to in the image
- **Theme preference**: Light or dark theme for this specific diagram

#### How Persistence Works

- **Per-image per-document**: Each image in each document can have its own saved settings
- **Automatic restoration**: When you open an image with saved settings, zoom and theme restore automatically
- **Persists across sessions**: Saved preferences are kept even after closing the application
- **Theme applied to document**: Saved diagram themes are also applied in the main document view
- **Stored locally**: Preferences are stored in the application's data directory

#### Clearing Saved Settings

1. Open the image with saved settings
2. Click the **Clear** button (🗑️ trash icon) - only visible when settings are saved
3. The content returns to its default state:
   - **All content**: Returns to match the main viewer's displayed size
   - **Theme**: Resets to match the document theme
4. The saved preferences are removed

#### Use Cases

| Use Case | Example |
|----------|---------|
| **Detailed diagrams** | Save zoomed-in view of complex architecture diagrams |
| **Small screenshots** | Save zoomed view for small UI screenshots |
| **Theme preference** | Keep a specific diagram in light theme while document uses dark |
| **Presentation prep** | Set optimal zoom and theme for each diagram before presenting |

### Keyboard Shortcuts in Viewer

| Shortcut | Action |
|----------|--------|
| `Escape` | Close the viewer |
| `+` or `=` | Zoom in |
| `-` | Zoom out |
| `0` or `1` | Fit to viewport width |
| `T` | Toggle theme (light/dark) |
| Arrow keys | Pan when zoomed in |

---

## Export

Export your Markdown documents to different formats.

### Export to HTML

1. Press `Ctrl+Shift+E` or go to **File** > **Export as HTML**
2. Choose the save location and filename
3. The HTML file will be created

<img src="./images/mpe_ui_export_html.jpg" alt="drawing" style="width:75%;"/>

**HTML Export Features**:

- Self-contained single file
- All styles embedded inline
- Mermaid diagrams rendered as SVG
- PlantUML diagrams embedded
- Math equations rendered
- Syntax highlighting preserved
- Works offline once exported

### HTML Export Settings

Customize how your HTML exports are generated. Access via **File** > **HTML Export Settings...**.

<img src="./images/mpe_ui_html_export_settings.jpg" alt="drawing" style="width:75%;"/>

**Available Settings**:

| Setting                  | Description                       | Default                           |
| ------------------------ | --------------------------------- | --------------------------------- |
| **Font Family**          | Main font for document text       | System default sans-serif         |
| **Mermaid Font Family**  | Font used in Mermaid diagrams     | Trebuchet MS, Verdana, Arial      |
| **Font Size Adjustment** | Adjust font size (-10 to +10)     | 0 (no adjustment)                 |
| **Background Color**     | Document background color         | Theme-appropriate (white or dark) |
| **Export Timeout**       | Maximum time for export (seconds) | 60 seconds                        |

**How to Configure HTML Export Settings**:

1. Go to **File** > **HTML Export Settings...**
2. Adjust settings as needed:
   - **Font Family**: Click to select from system fonts or enter a custom font stack
   - **Mermaid Font Family**: Choose font specifically for diagrams
   - **Font Size Adjustment**: Use slider or input to adjust size
   - **Background Color**: Click color picker to choose custom background
   - **Export Timeout**: Set maximum time allowed for export
3. Click **Save** to apply settings (or `Ctrl+Enter`)
4. Click **Reset to Defaults** to restore default values
5. Press `Escape` or click **Cancel** to discard changes

**Settings Persistence**:

- Settings are saved automatically when you click Save
- Applied to all future HTML exports
- Stored per application, not per document
- Background color adapts to current theme when reset to defaults

**Tips**:

- Preview fonts in the settings dialog before applying
- Increase timeout for very large documents with many diagrams
- Use system fonts for better cross-platform compatibility
- Custom background colors are preserved across theme changes

### Export to PDF

1. Press `Ctrl+E` or go to **File** > **Export as PDF**
2. Choose the save location and filename
3. A progress indicator appears during export
4. When complete, a notification offers options:
   - **Show**: Open the folder containing the file
   - **Dismiss**: Close the notification

<img src="./images/mpe_ui_export_pdf.jpg" alt="drawing" style="width:75%;"/>

**PDF Export Features**:

- Professional formatting
- Page breaks at appropriate locations
- Bookmarks generated from headings (clickable in PDF readers)
- Table of Contents with page numbers
- Diagrams rendered as vector graphics
- Math equations properly typeset
- Configurable margins and paper size

### PDF Export Settings

Customize how your PDF exports are generated. Access via **File** > **PDF Export Settings...**.

<img src="./images/mpe_ui_pdf_export_settings.jpg" alt="drawing" style="width:75%;"/>

**Available Settings**:

| Setting                  | Description                                   | Default                           |
| ------------------------ | --------------------------------------------- | --------------------------------- |
| **Font Family**          | Main font for document text                   | System default sans-serif         |
| **Mermaid Font Family**  | Font used in Mermaid diagrams                 | Trebuchet MS, Verdana, Arial      |
| **Font Size Adjustment** | Adjust font size (-10 to +10)                 | 0 (no adjustment)                 |
| **Background Color**     | Document background color                     | Theme-appropriate (white or dark) |
| **Paper Size**           | Page dimensions                               | A4                                |
| **Orientation**          | Page layout direction                         | Portrait                          |
| **Margins**              | Page margins (top, right, bottom, left) in mm | 10mm each                         |
| **Export Timeout**       | Maximum time for export (seconds)             | 60 seconds                        |

**Supported Paper Sizes**:

| Paper Size  | Dimensions    | Common Use             |
| ----------- | ------------- | ---------------------- |
| **Letter**  | 8.5 × 11 in   | US standard            |
| **Legal**   | 8.5 × 14 in   | US legal documents     |
| **Tabloid** | 11 × 17 in    | Large format           |
| **Ledger**  | 17 × 11 in    | Wide format            |
| **A0**      | 841 × 1189 mm | Technical drawings     |
| **A1**      | 594 × 841 mm  | Posters                |
| **A2**      | 420 × 594 mm  | Large prints           |
| **A3**      | 297 × 420 mm  | Diagrams               |
| **A4**      | 210 × 297 mm  | Standard international |
| **A5**      | 148 × 210 mm  | Booklets               |
| **A6**      | 105 × 148 mm  | Postcards              |

**How to Configure PDF Export Settings**:

1. Go to **File** > **PDF Export Settings...**
2. Adjust settings as needed:
   - **Font Family**: Click to select from system fonts or enter a custom font stack
   - **Mermaid Font Family**: Choose font specifically for diagrams
   - **Font Size Adjustment**: Use slider or input to adjust size (-10 to +10)
   - **Background Color**: Click color picker to choose custom background
   - **Paper Size**: Select from dropdown (Letter, A4, A3, etc.)
   - **Orientation**: Choose Portrait or Landscape
   - **Margins**: Set individual margins in millimeters
   - **Export Timeout**: Set maximum time allowed for export (seconds)
3. Click **Save** to apply settings (or `Ctrl+Enter`)
4. Click **Reset to Defaults** to restore default values
5. Press `Escape` or click **Cancel** to discard changes

**Settings Persistence**:

- Settings are saved automatically when you click Save
- Applied to all future PDF exports
- Stored per application, not per document
- Background color adapts to current theme when reset to defaults
- Margins are preserved even when paper size changes

**Orientation Behavior**:

- **Portrait**: Vertical layout (default for most documents)
- **Landscape**: Horizontal layout (better for wide diagrams and tables)

**Tips**:

- Preview fonts in the settings dialog before applying
- Use **Landscape** orientation for documents with wide Mermaid diagrams
- Increase timeout for very large documents (>100 pages or many diagrams)
- Reduce margins to fit more content per page
- Use **A3** or **Tabloid** for documents with large diagrams
- System fonts render faster and are more reliable than custom fonts
- Custom background colors are preserved across theme changes
- For printable documents, use white background regardless of theme

**Common Use Cases**:

| Use Case                    | Recommended Settings            |
| --------------------------- | ------------------------------- |
| **Technical Documentation** | A4, Portrait, 10mm margins      |
| **Architecture Diagrams**   | A3, Landscape, 5mm margins      |
| **Quick Reference**         | Letter, Portrait, 10mm margins  |
| **Wide Flowcharts**         | A4, Landscape, 10mm margins     |
| **Detailed Specs**          | Legal, Portrait, 15mm margins   |
| **Presentation Handouts**   | Letter, Landscape, 10mm margins |

### Export Progress

For large documents, export runs in the background:
- Progress spinner appears in the toolbar
- You can continue using the application
- Notification appears when complete

### Print

Press `Ctrl+P` to open the system print dialog.

---

## Markdown Features

### Basic Markdown

The viewer supports standard Markdown syntax:

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text** and *italic text* and ***bold italic***

- Bullet list
- Another item
  - Nested item

1. Numbered list
2. Second item

> Blockquote

[Link text](https://example.com)

![Image alt text](image.png)

`inline code`

---

| Column 1 | Column 2 |
|----------|----------|
| Cell 1   | Cell 2   |
```

### Extended Markdown

- **Task Lists**: `- [ ] Unchecked` and `- [x] Checked`
- **Strikethrough**: `~~deleted text~~`
- **Footnotes**: `Text[^1]` with `[^1]: Footnote content`
- **Tables**: GitHub-flavored Markdown tables
- **Emoji**: `:smile:` renders as emoji
- **Abbreviations**: Define abbreviations for automatic expansion

### Images and Sizing

You can embed images with optional sizing attributes:

#### Basic Image Syntax

```markdown
<!-- Standard image (natural size) -->
![Alt text](image.png)

<!-- With custom width in pixels -->
![Alt text](image.png){width=300}

<!-- With custom height in pixels -->
![Alt text](image.png){height=200}

<!-- With both width and height -->
![Alt text](image.png){width=400 height=300}

<!-- With percentage width -->
![Alt text](image.png){width=50%}

<!-- Using style attribute -->
![Alt text](image.png){style="width:50%;"}

<!-- Using URL sizing syntax -->
![Alt text](image.png =400x300)

<!-- Width only in URL syntax -->
![Alt text](image.png =400x)
```

#### Image Display Examples

**Standard image (natural size)**:

![Standard Image](./images/image.jpg)

**Fixed width (300px)**:

![Fixed Width 300px](./images/image.jpg){width=300}

**Fixed width (200px)**:

![Fixed Width 200px](./images/image.jpg){width=200}

**Fixed width (100px)**:

![Fixed Width 100px](./images/image.jpg){width=100}

**Percentage width (75%)**:

![Percentage 75%](./images/image.jpg){width=75%}

**Percentage width (50%)**:

![Percentage 50%](./images/image.jpg){width=50%}

**Percentage width (25%)**:

![Percentage 25%](./images/image.jpg){width=25%}

**Using style attribute (60% width)**:

![Style 60%](./images/image.jpg){style="width:60%;"}

**Using style with max-width**:

![Max Width](./images/image.jpg){style="max-width:400px;"}

**Fixed dimensions (400x200)**:

![Fixed 400x200](./images/image.jpg){width=400 height=200}

**Centered image using style**:

![Centered](./images/image.jpg){style="display:block; margin:0 auto; width:50%;"}

**Image with border**:

![With Border](./images/image.jpg){style="width:300px; border:2px solid #ccc; border-radius:8px;"}

**Image with shadow**:

![With Shadow](./images/image.jpg){style="width:300px; box-shadow:0 4px 8px rgba(0,0,0,0.3);"}

#### Sizing Syntax Reference

| Syntax | Example | Description |
|--------|---------|-------------|
| `{width=X}` | `{width=300}` | Set width in pixels |
| `{height=X}` | `{height=200}` | Set height in pixels |
| `{width=X height=Y}` | `{width=400 height=300}` | Set both dimensions |
| `{width=X%}` | `{width=50%}` | Set width as percentage |
| `{style="..."}` | `{style="width:60%;"}` | Inline CSS styles |
| `=WxH` | `image.png =400x300` | Width x Height in URL |
| `=Wx` | `image.png =400x` | Width only in URL |

**Supported Image Formats**: JPG, JPEG, PNG, GIF, BMP, WebP, SVG, ICO, TIFF

**Source Code Button**: Each image displays a `</>` button in the top-left corner. Click it to view the original Markdown or HTML source code used to embed the image. See [Source Code Button](#source-code-button) for details.

**Overlay Viewer**: When you click on an image with custom sizing, the overlay viewer opens at the same size as displayed in the main viewer. This ensures consistency between the document view and the detail view. You can then zoom in/out as needed and save your preferred zoom level.

### Video and Audio Files

Embed local video and audio files using the standard image syntax. The viewer automatically detects media files by extension:

#### Video Syntax

```markdown
<!-- Standard video -->
![Video description](video.mp4)

<!-- Video with pixel width -->
![Demo video](demo.mp4){width=640}

<!-- Video with percentage width -->
![Demo video](demo.mp4){style="width:60%;"}

<!-- Video with max-width -->
![Demo video](demo.mp4){style="max-width:800px; width:100%;"}
```

#### Video Display Examples

**Standard video (natural size)**:

![Standard Video](./images/sample.mp4)

**Video with fixed width (500px)**:

![Video 500px](./images/sample.mp4){width=500}

**Video with percentage width (80%)**:

![Video 80%](./images/sample.mp4){style="width:80%;"}

**Video with percentage width (60%)**:

![Video 60%](./images/sample.mp4){style="width:60%;"}

**Video with percentage width (40%)**:

![Video 40%](./images/sample.mp4){style="width:40%;"}

**Centered video**:

![Centered Video](./images/sample.mp4){style="display:block; margin:0 auto; width:70%;"}

<p align="center">
    <video src="./images/sample.mp4" controls width="400">
</p>

#### Audio Syntax

```markdown
<!-- Standard audio -->
![Audio description](audio.mp3)

<!-- Audio with custom width -->
![Podcast](podcast.mp3){style="width:100%;"}
```

#### Audio Display Examples

**Standard audio player**:

![Audio Player](./images/sample.mp3)

**Audio with full width**:

![Full Width Audio](./images/sample.mp3){style="width:100%;"}

**Audio with fixed width**:

![Fixed Width Audio](./images/sample.mp3){width=400}

#### Supported Formats

**Video Formats**: MP4, WebM, OGG, AVI, MOV, WMV, FLV, MKV

**Audio Formats**: MP3, WAV, OGG, FLAC, AAC, M4A

#### Video/Audio Features

- Autoplay with controls (video)
- Loop playback (video)
- Muted by default (for autoplay compatibility)
- Custom sizing with `{style="width:X%"}` or `{width=X}`
- Paths relative to the Markdown file location
- Native browser controls for playback
- **Source code button** (`</>`) to view original Markdown or HTML syntax

### Mermaid Diagrams

Create beautiful diagrams using Mermaid syntax. All major diagram types are supported.

#### Automatic Diagram Sizing

Mermaid diagrams are automatically sized based on their type and orientation to provide optimal viewing:

| Diagram Type | Width | Description |
|-------------|-------|-------------|
| Sequence diagrams | 100% | Wide diagrams for horizontal message flows |
| Gantt charts | 100% | Timeline-based charts need full width |
| Timeline diagrams | 100% | Horizontal time-based layouts |
| XY Charts | 100% | Charts with horizontal axes |
| Journey diagrams | 100% | User journey maps span horizontally |
| LR (Left-Right) flowcharts | 100% | `graph LR` or `direction LR` layouts |
| TD/TB (Top-Down) flowcharts | 70% | `graph TD` or `graph TB` layouts |
| State diagrams | 50% | Typically vertical state machines |
| Other diagrams | 60% | Default width for unlisted types |

All diagrams are centered in the viewer. These widths apply to both the main viewer and the overlay viewer at 100% zoom.

#### Flowcharts

Flowcharts can be drawn in different directions: TB (top-bottom), TD (top-down), BT (bottom-top), RL (right-left), LR (left-right).

**Top-Down Flowchart**:

```mermaid
graph TD
    A[Start] --> B{Decision?}
    B -->|Yes| C[Do Something]
    B -->|No| D[Do Something Else]
    C --> E[End]
    D --> E
```

**Left-Right Flowchart**:

```mermaid
graph LR
    A[Input] --> B[Process]
    B --> C{Valid?}
    C -->|Yes| D[Output]
    C -->|No| E[Error]
    E --> A
```

**Flowchart with Subgraphs**:

```mermaid
graph TB
    subgraph Frontend
        A[React App] --> B[Redux Store]
        B --> C[Components]
    end
    subgraph Backend
        D[API Server] --> E[Database]
        D --> F[Cache]
    end
    C --> D
```

**Node Shapes**:

```mermaid
graph LR
    A[Rectangle] --> B(Rounded)
    B --> C([Stadium])
    C --> D[[Subroutine]]
    D --> E[(Database)]
    E --> F((Circle))
    F --> G>Asymmetric]
    G --> H{Diamond}
    H --> I{{Hexagon}}
    I --> J[/Parallelogram/]
    J --> K[\Parallelogram Alt\]
    K --> L[/Trapezoid\]
    L --> M[\Trapezoid Alt/]
```

#### Sequence Diagrams

**Basic Sequence Diagram**:

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Hello Bob!
    B->>A: Hi Alice!
    A->>B: How are you?
    B->>A: I'm doing great!
```

**Sequence with Activations and Notes**:

```mermaid
sequenceDiagram
    participant U as User
    participant S as Server
    participant D as Database

    U->>+S: Login Request
    Note right of S: Validate credentials
    S->>+D: Query user
    D-->>-S: User data
    alt Valid credentials
        S-->>U: Login success
    else Invalid credentials
        S-->>-U: Login failed
    end
    Note over U,D: Authentication complete
```

**Sequence with Loops and Parallel**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    loop Every 5 seconds
        C->>S: Heartbeat
        S-->>C: Ack
    end

    par Parallel requests
        C->>S: Request A
    and
        C->>S: Request B
    end
    S-->>C: Response A
    S-->>C: Response B
```

#### Class Diagrams

**Basic Class Diagram**:

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound()
    }
    class Dog {
        +String breed
        +bark()
        +fetch()
    }
    class Cat {
        +String color
        +meow()
        +scratch()
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

**Class Diagram with Relationships**:

```mermaid
classDiagram
    class User {
        +int id
        +String username
        +String email
        +login()
        +logout()
    }
    class Order {
        +int orderId
        +Date orderDate
        +float total
        +addItem()
        +removeItem()
    }
    class Product {
        +int productId
        +String name
        +float price
    }
    class OrderItem {
        +int quantity
        +float subtotal
    }

    User "1" --> "*" Order : places
    Order "1" *-- "*" OrderItem : contains
    OrderItem "*" --> "1" Product : references
```

#### State Diagrams

**Basic State Diagram**:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing : Start
    Processing --> Success : Complete
    Processing --> Error : Fail
    Success --> [*]
    Error --> Idle : Retry
    Error --> [*] : Abort
```

**State Diagram with Composite States**:

```mermaid
stateDiagram-v2
    [*] --> Active

    state Active {
        [*] --> Idle
        Idle --> Running : execute
        Running --> Paused : pause
        Paused --> Running : resume
        Running --> Idle : stop
    }

    Active --> Terminated : shutdown
    Terminated --> [*]
```

#### Entity Relationship Diagrams

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        int id PK
        string name
        string email
    }
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        int id PK
        date orderDate
        int customerId FK
    }
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    PRODUCT {
        int id PK
        string name
        float price
    }
    ORDER_ITEM {
        int orderId FK
        int productId FK
        int quantity
    }
```

#### Gantt Charts

```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD

    section Planning
    Requirements     :a1, 2024-01-01, 7d
    Design           :a2, after a1, 14d

    section Development
    Backend API      :b1, after a2, 21d
    Frontend UI      :b2, after a2, 28d
    Integration      :b3, after b1, 7d

    section Testing
    Unit Tests       :c1, after b1, 14d
    E2E Tests        :c2, after b3, 7d

    section Deployment
    Staging          :d1, after c2, 3d
    Production       :d2, after d1, 2d
```

#### Pie Charts

```mermaid
pie showData
    title Browser Market Share
    "Chrome" : 65
    "Safari" : 19
    "Firefox" : 8
    "Edge" : 5
    "Other" : 3
```

#### Git Graphs

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Add feature A"
    branch develop
    checkout develop
    commit id: "Start feature B"
    commit id: "Continue B"
    checkout main
    commit id: "Hotfix"
    checkout develop
    commit id: "Complete B"
    checkout main
    merge develop id: "Merge develop"
    commit id: "Release v1.0"
```

#### Mind Maps

```mermaid
mindmap
    root((Project))
        Planning
            Requirements
            Design
            Timeline
        Development
            Backend
                API
                Database
            Frontend
                UI Components
                State Management
        Testing
            Unit Tests
            Integration Tests
            E2E Tests
        Deployment
            Staging
            Production
```

#### Timeline Diagrams

```mermaid
timeline
    title Company History
    2010 : Company Founded
         : First Product Launch
    2012 : Series A Funding
         : International Expansion
    2015 : IPO
         : 1M Users
    2018 : Acquisition of TechCo
    2020 : Cloud Platform Launch
         : 10M Users
    2023 : AI Integration
```

#### Quadrant Charts

```mermaid
quadrantChart
    title Product Priority Matrix
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 Plan
    quadrant-2 Do First
    quadrant-3 Eliminate
    quadrant-4 Delegate
    Feature A: [0.8, 0.9]
    Feature B: [0.3, 0.8]
    Feature C: [0.7, 0.3]
    Feature D: [0.2, 0.2]
    Feature E: [0.5, 0.6]
```

#### XY Charts

```mermaid
xychart-beta
    title "Monthly Sales 2024"
    x-axis [Jan, Feb, Mar, Apr, May, Jun]
    y-axis "Revenue (K)" 0 --> 100
    bar [30, 45, 62, 58, 73, 89]
    line [25, 40, 55, 52, 68, 82]
```

#### Journey Diagrams

```mermaid
journey
    title User Shopping Experience
    section Browse
        Visit site: 5: User
        Search product: 4: User
        View details: 4: User
    section Purchase
        Add to cart: 5: User
        Checkout: 3: User
        Payment: 2: User, System
    section Delivery
        Shipping: 4: System
        Receive: 5: User
```


### PlantUML Diagrams

Create UML and other diagrams using PlantUML syntax. Diagrams are rendered via the PlantUML public server.

**Note**: Use `plantuml` or `puml` as the code block language identifier.

#### Class Diagrams

**Basic Class Diagram**:

```plantuml
@startuml
class User {
  -id: int
  -name: string
  +getName(): string
  +setName(name: string): void
}

class Order {
  -id: int
  -date: Date
  +getTotal(): float
}

User "1" --> "*" Order : places
@enduml
```

**Class Diagram with Interfaces and Abstract Classes**:

```plantuml
@startuml
skinparam classAttributeIconSize 0

interface Drawable {
  +draw(): void
}

abstract class Shape {
  #x: int
  #y: int
  +{abstract} area(): double
  +move(dx: int, dy: int): void
}

class Circle extends Shape implements Drawable {
  -radius: double
  +area(): double
  +draw(): void
}

class Rectangle extends Shape implements Drawable {
  -width: double
  -height: double
  +area(): double
  +draw(): void
}

class Canvas {
  -shapes: List<Shape>
  +addShape(s: Shape): void
  +render(): void
}

Canvas "1" o-- "*" Shape
@enduml
```

**Class Diagram with Packages**:

```plantuml
@startuml
package "Domain Layer" {
  class Entity
  class ValueObject
  class Repository <<interface>>
}

package "Application Layer" {
  class UseCase
  class Service
}

package "Infrastructure Layer" {
  class DatabaseRepository implements Repository
  class ApiClient
}

UseCase --> Repository
Service --> Entity
DatabaseRepository --> Entity
@enduml
```

#### Sequence Diagrams

**Basic Sequence Diagram**:

```plantuml
@startuml
actor User
participant "Web App" as App
database "Database" as DB

User -> App: Login Request
App -> DB: Verify Credentials
DB --> App: User Data
App --> User: Login Success
@enduml
```

**Sequence with Grouping and Conditions**:

```plantuml
@startuml
actor Client
participant "API Gateway" as Gateway
participant "Auth Service" as Auth
participant "User Service" as User
database "Database" as DB

Client -> Gateway: POST /login
activate Gateway

Gateway -> Auth: Validate Token
activate Auth

alt Valid Token
    Auth --> Gateway: Token Valid
    Gateway -> User: Get User Info
    activate User
    User -> DB: Query User
    DB --> User: User Data
    User --> Gateway: User Info
    deactivate User
    Gateway --> Client: 200 OK + User Data
else Invalid Token
    Auth --> Gateway: Invalid Token
    deactivate Auth
    Gateway --> Client: 401 Unauthorized
end

deactivate Gateway
@enduml
```

**Sequence with Async Messages**:

```plantuml
@startuml
participant "Order Service" as Order
participant "Message Queue" as MQ
participant "Payment Service" as Payment
participant "Notification Service" as Notify

Order -> MQ: Publish OrderCreated
activate MQ

MQ ->> Payment: OrderCreated Event
activate Payment
Payment -> Payment: Process Payment
Payment -> MQ: Publish PaymentCompleted
deactivate Payment

MQ ->> Notify: PaymentCompleted Event
activate Notify
Notify -> Notify: Send Email
deactivate Notify

MQ --> Order: Ack
deactivate MQ
@enduml
```

#### Use Case Diagrams

```plantuml
@startuml
left to right direction

actor Customer
actor Admin
actor "Payment System" as PS

rectangle "E-Commerce System" {
  usecase "Browse Products" as UC1
  usecase "Add to Cart" as UC2
  usecase "Checkout" as UC3
  usecase "Process Payment" as UC4
  usecase "Manage Products" as UC5
  usecase "View Reports" as UC6
  usecase "Manage Users" as UC7
}

Customer --> UC1
Customer --> UC2
Customer --> UC3
UC3 --> UC4
UC4 --> PS

Admin --> UC5
Admin --> UC6
Admin --> UC7
Admin --> UC1

UC2 ..> UC1 : <<include>>
UC3 ..> UC2 : <<include>>
@enduml
```

#### Activity Diagrams

**Basic Activity Diagram**:

```plantuml
@startuml
start
:Receive Order;
if (In Stock?) then (yes)
  :Process Order;
  :Ship Order;
  :Send Confirmation;
else (no)
  :Notify Customer;
  :Backorder Item;
  if (Customer Accepts?) then (yes)
    :Wait for Stock;
    :Process Order;
    :Ship Order;
  else (no)
    :Cancel Order;
    :Refund Payment;
  endif
endif
stop
@enduml
```

**Activity with Swimlanes**:

```plantuml
@startuml
|Customer|
start
:Submit Order;

|Sales|
:Review Order;
if (Valid?) then (yes)
  :Approve Order;
else (no)
  |Customer|
  :Revise Order;
  |Sales|
  :Review Order;
endif

|Warehouse|
:Pick Items;
:Pack Order;
:Ship Order;

|Customer|
:Receive Order;
stop
@enduml
```

#### State Diagrams

**Basic State Diagram**:

```plantuml
@startuml
[*] --> Draft

Draft --> Submitted : submit()
Submitted --> UnderReview : startReview()
UnderReview --> Approved : approve()
UnderReview --> Rejected : reject()
Rejected --> Draft : revise()
Approved --> Published : publish()
Published --> [*]

Draft : entry / loadDraft()
UnderReview : do / notifyReviewers()
Approved : entry / sendApprovalEmail()
@enduml
```

**State with Composite States**:

```plantuml
@startuml
[*] --> Active

state Active {
  [*] --> Idle
  Idle --> Running : start
  Running --> Paused : pause
  Paused --> Running : resume
  Running --> Idle : stop

  state Running {
    [*] --> Processing
    Processing --> Waiting : needsInput
    Waiting --> Processing : inputReceived
  }
}

Active --> Terminated : shutdown
Terminated --> [*]
@enduml
```

#### Component Diagrams

```plantuml
@startuml
package "Frontend" {
  [Web Browser] as Browser
  [Mobile App] as Mobile
}

package "API Gateway" {
  [Load Balancer] as LB
  [API Router] as Router
}

package "Microservices" {
  [User Service] as UserSvc
  [Order Service] as OrderSvc
  [Product Service] as ProductSvc
  [Payment Service] as PaymentSvc
}

package "Data Layer" {
  database "User DB" as UserDB
  database "Order DB" as OrderDB
  database "Product DB" as ProductDB
}

package "External" {
  [Payment Gateway] as PayGW
  [Email Service] as Email
}

Browser --> LB
Mobile --> LB
LB --> Router
Router --> UserSvc
Router --> OrderSvc
Router --> ProductSvc
Router --> PaymentSvc

UserSvc --> UserDB
OrderSvc --> OrderDB
ProductSvc --> ProductDB
PaymentSvc --> PayGW
OrderSvc --> Email
@enduml
```

#### Deployment Diagrams

```plantuml
@startuml
node "Web Server" {
  [Nginx] as nginx
  [Node.js App] as app
}

node "Application Server" {
  [API Service] as api
  [Worker Service] as worker
}

cloud "AWS" {
  node "RDS" {
    database "PostgreSQL" as db
  }

  node "ElastiCache" {
    database "Redis" as cache
  }

  node "S3" {
    storage "File Storage" as s3
  }
}

cloud "External Services" {
  [Stripe] as stripe
  [SendGrid] as sendgrid
}

nginx --> app
app --> api
api --> db
api --> cache
api --> s3
worker --> db
worker --> stripe
worker --> sendgrid
@enduml
```

#### Object Diagrams

```plantuml
@startuml
object "john : User" as john {
  id = 1
  name = "John Doe"
  email = "john@example.com"
}

object "order1 : Order" as order1 {
  id = 101
  status = "Completed"
  total = 150.00
}

object "order2 : Order" as order2 {
  id = 102
  status = "Pending"
  total = 75.50
}

object "item1 : OrderItem" as item1 {
  productId = 501
  quantity = 2
  price = 50.00
}

object "item2 : OrderItem" as item2 {
  productId = 502
  quantity = 1
  price = 50.00
}

john --> order1 : places
john --> order2 : places
order1 --> item1 : contains
order1 --> item2 : contains
@enduml
```

#### Entity Relationship Diagrams

```plantuml
@startuml
entity "Customer" as customer {
  *customer_id : int <<PK>>
  --
  *name : varchar(100)
  *email : varchar(255)
  phone : varchar(20)
  created_at : timestamp
}

entity "Order" as order {
  *order_id : int <<PK>>
  --
  *customer_id : int <<FK>>
  *order_date : date
  *status : varchar(20)
  total_amount : decimal(10,2)
}

entity "OrderItem" as orderitem {
  *item_id : int <<PK>>
  --
  *order_id : int <<FK>>
  *product_id : int <<FK>>
  *quantity : int
  *unit_price : decimal(10,2)
}

entity "Product" as product {
  *product_id : int <<PK>>
  --
  *name : varchar(200)
  *price : decimal(10,2)
  description : text
  stock_quantity : int
}

customer ||--o{ order
order ||--|{ orderitem
product ||--o{ orderitem
@enduml
```

#### Mind Maps

```plantuml
@startmindmap
* Software Architecture
** Frontend
*** React
*** Vue
*** Angular
** Backend
*** Node.js
*** Python
*** Java
** Database
*** SQL
**** PostgreSQL
**** MySQL
*** NoSQL
**** MongoDB
**** Redis
** DevOps
*** CI/CD
*** Containers
*** Cloud
@endmindmap
```

#### Gantt Charts

```plantuml
@startgantt
project starts 2024-01-01
[Requirements] lasts 10 days
[Design] lasts 15 days
[Design] starts at [Requirements]'s end
[Backend Development] lasts 30 days
[Backend Development] starts at [Design]'s end
[Frontend Development] lasts 25 days
[Frontend Development] starts at [Design]'s end
[Integration] lasts 10 days
[Integration] starts at [Backend Development]'s end
[Testing] lasts 15 days
[Testing] starts at [Integration]'s end
[Deployment] lasts 5 days
[Deployment] starts at [Testing]'s end
@endgantt
```

#### Work Breakdown Structure (WBS)

```plantuml
@startwbs
* Project
** Planning
*** Requirements
*** Design
** Development
*** Backend
**** API
**** Database
*** Frontend
**** UI Components
**** State Management
** Testing
*** Unit Tests
*** Integration Tests
*** E2E Tests
** Deployment
*** Staging
*** Production
@endwbs
```

#### JSON Visualization

```plantuml
@startjson
{
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "roles": ["admin", "user"],
    "settings": {
      "theme": "dark",
      "notifications": true
    }
  },
  "orders": [
    {"id": 101, "total": 150.00},
    {"id": 102, "total": 75.50}
  ]
}
@endjson
```

#### YAML Visualization

```plantuml
@startyaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-app:latest
          ports:
            - containerPort: 8080
@endyaml
```

#### Timing Diagrams

```plantuml
@startuml
robust "Web Server" as WS
concise "Client" as C

@0
C is Idle
WS is Waiting

@100
C is Requesting
WS is Processing

@200
C is Waiting
WS is Responding

@300
C is Receiving
WS is Idle

@400
C is Idle
@enduml
```

### Math Equations (KaTeX)

Write mathematical equations using LaTeX syntax. The viewer uses KaTeX for fast, high-quality math rendering.

#### Inline Math

Inline equations appear within the text flow. Use single `$` delimiters on the **same line** as surrounding text:

```markdown
The quadratic formula is $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ and solves any quadratic.

Einstein's equation $E = mc^2$ relates energy and mass.

Greek symbols like $\alpha$, $\beta$, $\gamma$ render inline.
```

Shown as (without border):

<div style="border: 2px solid; padding: 10px;">

The quadratic formula is $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ and solves any quadratic.

Einstein's equation $E = mc^2$ relates energy and mass.

Greek symbols like $\alpha$, $\beta$, $\gamma$ render inline.

</div>


#### Block Math (Display Mode)

Block equations are centered on their own line. Use `$$` delimiters on **separate lines**:

```markdown
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

Shown as:

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$


**Inline vs Block Distinction**:
- **Inline**: `$...$` on the same line as text stays inline
- **Block**: `$$...$$` on separate lines displays centered with vertical spacing

#### System of Equations

```markdown
$$
\begin{cases}
x + y = 10 \\
2x - y = 5
\end{cases}
$$
```

Shown as:

$$
\begin{cases}
x + y = 10 \\
2x - y = 5
\end{cases}
$$


#### Matrices

```markdown
$$
\begin{pmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{pmatrix}
$$
```

Shown as:

$$
\begin{pmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{pmatrix}
$$


#### Complex Equations

```markdown
$$
\begin{aligned}
\nabla \times \vec{\mathbf{B}} -\, \frac{1}{c}\, \frac{\partial\vec{\mathbf{E}}}{\partial t} &= \frac{4\pi}{c}\vec{\mathbf{j}} \\
\nabla \cdot \vec{\mathbf{E}} &= 4 \pi \rho
\end{aligned}
$$
```

Shown as:

$$
\begin{aligned}
\nabla \times \vec{\mathbf{B}} -\, \frac{1}{c}\, \frac{\partial\vec{\mathbf{E}}}{\partial t} &= \frac{4\pi}{c}\vec{\mathbf{j}} \\
\nabla \cdot \vec{\mathbf{E}} &= 4 \pi \rho
\end{aligned}
$$

#### Common Math Expressions

| Expression | Syntax | Result |
|------------|--------|--------|
| Fractions | `$\frac{a}{b}$` | Fraction a/b |
| Square root | `$\sqrt{x}$` | Square root |
| Subscript | `$x_i$` | x subscript i |
| Superscript | `$x^2$` | x squared |
| Sum | `$\sum_{i=1}^n$` | Summation |
| Integral | `$\int_a^b$` | Integral |
| Limit | `$\lim_{x \to 0}$` | Limit |
| Greek | `$\alpha \beta \gamma$` | Greek letters |

For a complete list of supported symbols, see the [KaTeX documentation](https://katex.org/docs/supported.html).

### Code Blocks

Syntax highlighting for 100+ programming languages:

````markdown
```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}
greet('World');
```

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

```rust
fn main() {
    println!("Hello, Rust!");
}
```
````

Shown as:

```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}
greet('World');
```

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

```rust
fn main() {
    println!("Hello, Rust!");
}

```
---

## Keyboard Shortcuts Reference

### File Operations

| Shortcut | Action |
|----------|--------|
| `Ctrl+T` | New tab (empty) |
| `Ctrl+N` | New window |
| `Ctrl+Shift+N` | New window (alternate) |
| `Ctrl+O` | Open file (as new tab) |
| `Ctrl+Shift+O` | Open recent file |
| `Ctrl+W` | Close current tab |
| `Ctrl+Shift+W` | Close current window |
| `Ctrl+E` | Export as PDF |
| `Ctrl+Shift+E` | Export as HTML |
| `Ctrl+P` | Print |

### Tab Navigation

| Shortcut | Action |
|----------|--------|
| `Ctrl+Tab` | Switch to next tab |
| `Ctrl+Shift+Tab` | Switch to previous tab |
| Middle-click on a tab | Close that tab |
| Double-click on a preview tab | Promote it to a permanent tab |
| Drag a tab | Reorder within the tab bar |

### Edit Operations

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Copy selected text |
| `Ctrl+A` | Select all |

### Search

| Shortcut | Action |
|----------|--------|
| `Ctrl+F` | Find in page (search bar) |
| `Ctrl+G` or `F3` | Find next |
| `Ctrl+Shift+G` | Find previous |
| `Ctrl+Shift+H` | Search all (sidebar) |

### View

| Shortcut | Action |
|----------|--------|
| `Ctrl+R` | Reload file |
| `Ctrl+Shift+R` | Force reload |
| `Ctrl+Shift+F` | Toggle files panel |
| `Ctrl+B` | Toggle outline panel |
| `Ctrl+Shift+T` | Toggle theme |
| `Ctrl+Shift+M` | Collapse / restore the native menu bar (Windows / Linux) |
| `Ctrl+Alt+C` | Toggle compact tab density |
| `Ctrl++` | Zoom in |
| `Ctrl+-` | Zoom out |
| `Ctrl+0` | Reset zoom |

### Navigation

| Shortcut | Action |
|----------|--------|
| `Home` | Go to start |
| `End` | Go to end |
| `Ctrl+Up` | Previous heading |
| `Ctrl+Down` | Next heading |

### Image/Diagram Overlay

| Shortcut | Action |
|----------|--------|
| `Escape` | Close overlay |
| `+` or `=` | Zoom in |
| `-` | Zoom out |
| `0` or `1` | Fit to width |
| `T` | Toggle theme (light/dark) |
| Arrow keys | Pan image |

---

## Troubleshooting

### Application Won't Start

1. **Check system requirements**: Node.js 18+ required
2. **Rebuild the application**:
   ```bash
   cd packages/desktop
   rm -rf dist node_modules
   npm install
   npm run build
   npm start
   ```

### "Waiting for content" Message

1. Open a file using `Ctrl+O`
2. Check the developer console (View > Toggle Developer Tools) for errors
3. Ensure the file is a valid Markdown file

### Export Fails

1. Check you have write permissions to the destination folder
2. For PDF export, ensure sufficient disk space
3. Check the developer console for specific error messages

### PlantUML Diagrams Not Loading

1. Check your internet connection (PlantUML uses a public server)
2. Wait a few seconds - large diagrams take time to render
3. Check for syntax errors in your PlantUML code

### Theme Not Persisting

Theme preferences are saved automatically. If not persisting:
1. Restart the application
2. Check file permissions for the app's user data directory

### Images Not Displaying

1. Ensure image paths are correct (relative to the Markdown file)
2. Check that image files exist at the specified location
3. For remote images, check your internet connection

### Slow Performance with Large Files

1. Close unused sidebars to reduce rendering
2. Consider splitting very large documents
3. Reduce the number of complex diagrams if possible

---

## Appendix

### Configuration File Locations

| Platform | Location |
|----------|----------|
| Linux | `~/.config/markdown-preview-enhanced/` |
| macOS | `~/Library/Application Support/markdown-preview-enhanced/` |
| Windows | `%APPDATA%\markdown-preview-enhanced\` |

### Stored Preferences

The application stores:
- **Tab session** (per window: tab list, file paths, active tab, pinned state, preview state)
- Window size and position (per window)
- Theme preference (light/dark)
- Native menu bar visibility (Windows / Linux)
- Tab density (normal / compact)
- Document zoom level
- Recent files list
- Sidebar visibility states
- Per-image/diagram saved zoom levels
- Per-diagram saved theme preferences
- Markdown Viewer typography settings (font families, size adjustment)

### Resources

- **Mermaid Documentation**: https://mermaid.js.org/
- **PlantUML Documentation**: https://plantuml.com/
- **KaTeX Documentation**: https://katex.org/docs/supported.html
- **Catppuccin Themes**: https://github.com/catppuccin
