# Giga Mappy v2.0

**Giga Mappy** is a modern, heavily upgraded version of **Mappy 1.5** — the classic map editor for **Total Annihilation**.

It brings a clean **Dark & Light Mode** look, smooth Photoshop-style navigation, combined terrain & feature editing, a built-in **Custom & Animated Feature Creator**, and much easier **Height Editing** — all designed to make mapmaking faster and more enjoyable.

> **Portable Windows app** — no installation needed. Just extract `Giga-Mappy-v2.0.zip` and run **`Giga Mappy v2.exe`**.

![Giga Mappy v2.0 — Dark Mode workspace with multiple open maps, metal spot values, an animated custom feature, and the minimap with Start Positions](images/01_overview_dark_mode.jpg)

---

## ✨ What You Can Do in Giga Mappy v2.0

### 🧭 Modern Look & Easy Navigation
- **Dark Mode & Light Mode** — clean, modern interface with Dark Mode by default, optional Light Mode, and adjustable interface size for larger monitors.
- **Smooth Zoom & Wide Map Overview** — zoom smoothly toward your cursor (`Ctrl + Scroll` or `Ctrl + +` / `-`), zoom far out (`25%` and beyond) to see the whole layout at once, fit the map to your window (`Ctrl + 0`), or snap back to true in-game 100% scale (`Ctrl + 1`).
- **Effortless Camera Movement** — move smoothly around the map with **`Space + LMB` or Middle Mouse Button** *(recommended — the fastest and smoothest way to pan)*, or use **`WASD`** / **Arrow Keys** (hold `Shift` to move 2× faster).
- **Multiple Maps in Tabs** — open several maps at once (`Ctrl + Tab`), easily copy pieces between them, and open recent maps straight from the welcome screen (or simply drag & drop a map onto the window).
- **Automatic TA Setup & Custom Shortcuts** — automatically finds your Total Annihilation maps, tilesets, and features, and lets you customize shortcuts anytime (`F1`).

![Wide Zoom-Out Overview (25%) with the Minimap showing player Start Positions](images/02_zoom_out_overview.jpg)

---

### 🎨 Terrain Editing & Smart Selections
- **Flexible Custom Selections** — add to your selection (`Shift + Drag`) or cut pieces out (`Alt + Drag`) so you can grab only what you need and skip the things you want to leave untouched.

![Flexible custom selections — adding areas with Shift+Drag and cutting out notches or holes with Alt+Drag](images/03_compound_selection.jpg)

- **Select Terrain + Features Together (`Ctrl + Shift + Drag`)** — select, move, copy, paste, flip, and rotate **ground and map objects at the same time** from any tab, with full Undo/Redo.

![Combined Terrain + Features Selection (Ctrl + Shift + Drag) moving ground, metal spots, trees, and props together](images/04_combined_terrain_features.jpg)

- **3 Precision Levels (`32×32`, `8×8`, `1×1`)** — switch anytime between classic tile editing (`32×32`), finer `8×8` editing, and pixel-accurate `1×1` editing for both terrain and features.
- **Clone Stamp (`C`), Rotate, Flip & Fill** — clone terrain like in Photoshop (`Alt + LMB` to pick the source — copies height by default), rotate 90° (`Ctrl + R`), flip horizontally/vertically, or fill empty areas via right-click.
- **Automatic TA 256-Color Palette & Large Images** — any image you drop or import into Giga Mappy (even huge `10,000+ px` maps) is automatically converted to Total Annihilation's 256-color palette.
- **Map Resize & Mirroring** — expand or crop maps on any side with a clear summary of the new map dimensions, and mirror maps (Left-to-Right, Top-to-Bottom, 4-Way, Rotate 180°).

---

### 🌲 Upgraded Feature Tools & Paint Brush
- **New Right-Click Options on Any Feature** — right-click any object on the map (or in the sidebar) for quick tools that were never in original Mappy:
  - **Paint with `'...'`** — immediately start placing that object without searching for it in the sidebar.
  - **★ Add / Remove Favorites** — save your favorite trees, rocks, and metal spots into your own categories and reorder them with Drag & Drop.
  - **Create Custom Feature from `'...'`** — copy any existing object (including animated ones) and customize its look or stats as your own Custom Feature.
  - **Show `'...'` Properties...** — check its size, HP, metal/energy value, Mex income (`m/s`), and destruction/reclaim stages, or copy & paste its settings.

![Right-click Feature menu on the map — quick Paint With, Favorites, Create Custom Feature, and Feature Properties](images/05_feature_context_menu.jpg)

- **Feature Paint Brush (`B`) with Multi-Feature Mixing** — hold **`Ctrl + Click`** in the sidebar to **select several features at once** (for example 4 different tree types) and paint natural, varied forests in a single brush stroke. Choose Circle, Square, Diamond, or Spray shapes, adjust density down to `0.1%`, prevent overlapping with **Respect Feature Footprint**, erase with `RMB`, resize on the fly (`[` / `]` or `Alt + Scroll`), and undo an entire stroke in one click.

![Feature Paint Brush painting a varied forest with 4 tree types selected at once via Ctrl+Click](images/05b_feature_paint_brush_mix.jpg)

- **Clear Metal Income (`m/s`) & Fast Search** — see exact Mex income (`m/s`) right on metal spot tiles, view the **total `m/s`** of selected metal spots in the top bar, and search all features by name, size (`2x2`), or tags (`metal`, `reclaim`, `invisible`).

---

### 🧩 Custom Features & Animated Features (Drag & Drop)
- **Just Drop an Image into the Editor** — drag & drop or paste any image straight onto your map and choose whether to paste it onto the ground or turn it into a ready-to-use **Custom Feature**.

![Drop or paste an image straight into Giga Mappy to paste it as terrain or create a Custom Feature](images/06_paste_external_image.jpg)

- **Static & Animated Custom Features** — build your own static objects or **animated map features** directly from a series of PNG frames or an animated GIF:
  - Preview how it will look in Total Annihilation, with a clear green **Footprint on top** guide so alignment is effortless (supports footprints up to `64×64`).
  - Set up **Flammable** objects with built-in fire/burn animations, **Geothermal Vents**, **Metal Deposits**, **Auto-Reclaim**, **Ping-Pong** animations, and multi-stage reclaim/destruction chains.
  - **Clean Map Saving** — everything is packed straight into your map file automatically, and if you delete a custom object or animation from your map, it is cleaned up on save so your map file stays small.

![Custom Feature Editor with live preview, green Footprint on top guide, animation loader, and customizable properties](images/07_custom_feature_editor.jpg)

---

### ⛰️ Clearer Height Editing, Measure Tool & Start Positions
- **Redesigned Height Editing (`3`)** — cleaner, easier-to-understand height tools: **Soft Sculpt**, **Hard Sculpt**, **Flatten / Set**, smooth **Smooth** brush, **Ramp** (2-point ramps), and **Void**:
  - Pick **Circle** or **Square** brushes (up to size `100`), resize quickly with `Alt + RMB` drag, toggle **Heightmap**, **Height Grid**, **Passability**, and **Voids** overlays in one click, and adjust **Sea Level** with a visual color bar.
  - **Passability Overlay** clearly shows where regular ground units can move and highlights impassable terrain in **orange**.

![Redesigned Height Editing panel with Circle/Square brush shapes, quick View Overlays, and Sea Level bar](images/08_height_editing_panel.png)

- **Upgraded Measure Tool (`R`)** — measure distances in pixels, tiles, and TA weapon/unit range, plus elevation change (`H`). Stays easy to read even when zoomed out, follows your view on long measurements, and lets you **grab either end** to adjust the ruler anytime.

![Measure Tool (R) showing distance, tile count, TA range, and height difference with adjustable endpoints](images/09_measure_tool.jpg)

- **Precise Commander Start Positions (`4`)** — shows the exact **2×2 Commander footprint and spawn point**, making symmetrical bases and tight mex/factory placement quick and accurate.

![Precise Commander Start Position with 2x2 ground footprint and exact spawn point next to metal spots](images/10_commander_start_position.jpg)

- **Minimap & Pre-Save Checks** — fast high-quality minimap generator (`Ctrl + G`) with a **Show starts** toggle, **Map Statistics**, and automatic warnings before saving if any feature overlaps another or sits on a Void tile (with one-click jump to the problem spot).

---

## ⌨️ Essential Shortcuts

| Action | Shortcut |
|---|---|
| Switch Sidebar Tabs (Sections / Features / Height / Starts) | `1` / `2` / `3` / `4` |
| Zoom In / Out | `Ctrl + Scroll` or `Ctrl + +` / `Ctrl + -` |
| Fit Map to Window / Reset 100% | `Ctrl + 0` / `Ctrl + 1` |
| Move Camera | `Space + LMB` or `Middle Mouse` *(recommended)*, `WASD` / `Arrow Keys` (`Shift` = 2×) |
| Add / Cut Out Selection | `Shift + Drag` / `Alt + Drag` |
| Select Terrain + Features Together | `Ctrl + Shift + Drag` |
| Feature / Height Paint Brush | `B` |
| Clone Stamp (Pick Source: `Alt + LMB`) | `C` |
| Increase / Decrease Brush Size | `]` / `[`, `Alt + Scroll`, or `Alt + RMB Drag` |
| Rotate 90° / Flip Horizontal | `Ctrl + R` / `Ctrl + Shift + H` |
| Toggle Minimap / Heightmap / Ruler | `M` / `Ctrl + H` / `R` |
| Generate Minimap / Save Map | `Ctrl + G` / `Ctrl + S` |
| Full Shortcuts List & Customization | `F1` |

---

## 🚀 Getting Started

1. Download **`Giga-Mappy-v2.0.zip`** from the [Releases](../../releases) page.
2. Extract the folder anywhere on your computer (portable — no installer needed).
3. Run **`Giga Mappy v2.exe`**.

### Requirements
- **Windows 10 / 11**.
- An installation of **Total Annihilation** (or TA mod files) for tilesets and features.

> **Note about Windows SmartScreen:** Because `Giga Mappy v2.exe` is an unsigned indie release, Windows Defender SmartScreen may show a warning on first launch. Click **More info → Run anyway** to start the editor.

---

## 📜 Credits & License

- Original author of **Mappy 1.5**: **Armoured Fish**.
- **Giga Mappy** is a fork created by **Dioxide**.
- Licensed under the **MIT License** — see `licenses\LICENSE.txt` for details.
