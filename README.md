# Giga Mappy

**Giga Mappy** is a modern, heavily upgraded fork of **Mappy 1.5** — the classic map editor for **Total Annihilation** (`.tnt`, `.ota`, `.hpi`, `.ufo`, `.ccx`).

It preserves **100% backward compatibility** with Total Annihilation and existing Mappy projects while bringing Photoshop-style navigation, sub-tile & pixel precision, multi-tab editing, a Feature Paint Brush, a built-in Custom Feature Creator, and dozens of quality-of-life improvements — all with **full Undo/Redo support**.

> Portable Windows app — no installation required. Just extract `Giga-Mappy-v1.0.zip` and run `Giga Mappy.exe`.

---

## ✨ What's New in Giga Mappy v1.0

### 🧭 Navigation & Modern Workspace
- **Smooth Zoom & Pan** — zoom smoothly toward the cursor (`Ctrl + Scroll`, `Ctrl + +` / `Ctrl + -`), Fit Map to Window (`Ctrl + 0`), Reset to 100% (`Ctrl + 1`), Zoom to Selection (`Shift + 2`), and pan freely with `Space + LMB` or Middle Mouse Button.
- **Multi-Tab Editing** — open and work on multiple maps simultaneously (`Ctrl + Tab`), with independent sidebar mode, tool, and overlay states per tab.
- **UI Scaling** — crisp interface with configurable scaling (100%–150%) for high-DPI monitors.
- **Auto-Detection of TA Assets** — automatically discovers Total Annihilation / mod folders containing `.hpi`, `.ccx`, and `.ufo` archives without manual path hunting.
- **Customizable Keyboard Shortcuts** — view and rebind shortcuts anytime (`F1`).

### 🎨 Terrain Editing, Selections & Precision
- **Compound Non-Rectangular Selections** — add to your selection (`Shift + Drag`) and subtract / cut holes (`Alt + Drag`) for arbitrary shapes.
- **Multi-Precision Terrain Editing** — switch on the fly between `32×32 px` (`Alt + 1`), `8×8 px` (`Alt + 3`), and pixel-accurate `1×1 px` (`Alt + 4`) editing.
- **Transforms & Palette** — Rotate 90° (`Ctrl + R` / `Ctrl + Shift + R`), Flip Horizontal/Vertical (`Ctrl + Shift + H` / `Ctrl + Shift + V`), Copy Selection to Palette (`Ctrl + Shift + C`), and Fill Map / Fill Empty Areas via right-click menu.
- **Clone Stamp Tool (`C`)** — Photoshop-style terrain cloning (`Alt + LMB` to pick source) with optional synchronized heightmap cloning and single-step Undo.
- **External Image Import & Paste** — paste or import PNG, BMP, JPG, WebP, or JFIF images directly onto your map with automatic TA palette quantization.
- **Map Resize & Symmetry** — expand or crop existing maps on any edge (in TA units or tiles) with live preview, and mirror maps (Left-to-Right, Top-to-Bottom, 4-Way, Rotate 180°).

### 🌲 Features, Favorites & Paint Brush
- **Feature Paint Brush (`B`)** — paint forests and mixed features (`Ctrl + Click` multiple features to mix them!) with Circle, Square, Diamond, and Spray shapes, density down to `0.1%`, footprint collision spacing, `RMB` erasing, live brush resizing (`[` / `]` or `Alt + Scroll`), and batched single-stroke Undo.
- **★ Favorites & Smart Search** — organize your go-to trees, rocks, and metal deposits into custom categories (from the sidebar or by right-clicking objects directly on the map) and search across all worlds by name, footprint (`2x2`), or tags (`metal`, `reclaim`, `invisible`).
- **Feature Properties Inspector** — right-click any feature (on the map or in the sidebar) → **Show '...' Properties...** to view its sprite, ground footprint, anchor offset, HP, Hit Density, Metal/Energy, Mex yield (`m/s`), and transformation chains (`featuredead`, `featurereclamate`, `featureburnt`).
- **Custom Feature Creator & Editor** — turn any image into a TA-ready custom feature (`.gaf` + `.tdf`) with smart presets, live TA-palette & footprint preview, multi-stage shrinking reclaim/destruction chains, and automatic bundling into exported `.ufo`/`.hpi` archives.
- **Group Feature Editing & Metal Spot Badges** — select, drag, copy, and paste multiple features together; invisible metal deposits render as clear footprint-sized badges showing exact Mex yield (`m/s`).

### ⛰️ Heightmap, Overlays & Map Validation
- **Redesigned Height Editing Panel (`3`)** — quick tile buttons for Hard Brush, Soft Brush, **Smooth**, **Ramp** (2-point smooth ramps), **Void Edit**, and **Area Edit** (Solid & Offset modes with instant live-syncing sliders).
- **View Overlays** — Grayscale Heightmap Contours (`Ctrl + H`), 3D Height Grid, **Passability Overlay** (calibrated for TA / TA: Escalation with on-screen legend), Voids, and Metal/Geo overlay.
- **Ruler / Measure Tool (`R`) & Map Statistics** — measure distances in pixels and TA weapon/unit ranges, and inspect full map stats.
- **Pre-Save Validation** — automatically detects features placed on Void tiles and overlapping feature footprints before saving, with **Show on Map** camera jump and animated highlight.
- **Fast High-Quality Minimap Generator (`Ctrl + G`)** — crisp minimap generation with progress and cancellation support.

---

## ⌨️ Essential Shortcuts

| Action | Shortcut |
|---|---|
| Switch Sidebar Tabs (Sections / Features / Height / Starts) | `1` / `2` / `3` / `4` |
| Zoom In / Out | `Ctrl + Scroll` or `Ctrl + +` / `Ctrl + -` |
| Fit Map to Window / Reset 100% | `Ctrl + 0` / `Ctrl + 1` |
| Pan View | `Space + LMB` or `Middle Mouse` |
| Add / Subtract Selection | `Shift + Drag` / `Alt + Drag` |
| Terrain Precision (`32×32` / `8×8` / `1×1`) | `Alt + 1` / `Alt + 3` / `Alt + 4` |
| Feature / Height Paint Brush | `B` |
| Clone Stamp (Pick Source: `Alt + LMB`) | `C` |
| Increase / Decrease Brush Size | `]` / `[` or `Alt + Scroll` |
| Rotate 90° / Flip Horizontal | `Ctrl + R` / `Ctrl + Shift + H` |
| Toggle Minimap / Heightmap / Ruler | `M` / `Ctrl + H` / `R` |
| Generate Minimap / Save Map | `Ctrl + G` / `Ctrl + S` |
| Full Shortcuts List & Customization | `F1` |

---

## 🚀 Getting Started

1. Download **`Giga-Mappy-v1.0.zip`** from the [Releases](../../releases) page.
2. Extract the folder anywhere on your computer (portable — no installer needed).
3. Run **`Giga Mappy.exe`**.

### Requirements
- **Windows 10 / 11** (uses the built-in **.NET Framework 4.5.2+**).
- An installation of **Total Annihilation** (or TA mod assets `.hpi` / `.ccx` / `.ufo`) for tilesets and features.

> **Note about Windows SmartScreen:** Because `Giga Mappy.exe` is an unsigned indie release, Windows Defender SmartScreen may show a warning on first launch. Click **More info → Run anyway** to start the editor.

---

## 📜 Credits & License

- Based on **Mappy 1.5** by **ArmouredFish** and **TAUtil**.
- Licensed under the **MIT License** — see `LICENSE.txt` for details.
