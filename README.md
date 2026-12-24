<p align="center">
  <img src="assets/1.png" alt="kwframe Preview 1" width="850">
</p>

<p align="center">
  <img src="assets/2.png" alt="kwframe Preview 2" width="420">
  <img src="assets/3.png" alt="kwframe Preview 3" width="420">
</p>

<p align="center">
  <img src="assets/4.png" alt="kwframe Preview 4" width="850">
</p>

# kwframe

**The 100% Client-Side Sketch-Style Wireframing & Prototyping Tool.**

Design hand-drawn, low-fidelity UI wireframes and interactive multi-page prototypes directly in your browser. Zero installs, zero backend, total privacy—your projects stay in your browser's `localStorage` and export cleanly to JSON, PNG, or PDF.

## ✨ Why kwframe?

* ✏️ **Hand-Drawn Sketch Aesthetic:** Every box, arrow, button, icon, and device frame is rendered on HTML5 Canvas with a seeded jitter algorithm and **Balsamiq Sans** typography.
* 🔗 **Interactive Preview Mode:** Click buttons, toggle switches, drag sliders, open dropdowns, switch tabs, select table rows, type into inputs, and navigate between linked pages with Back/Forward history (`ESC` to exit).
* 📦 **Single-File Architecture:** Everything (UI, CSS, canvas engine, i18n, project manager) lives in a single `kwframedesk.html` file.
* 📱 **Desktop & Touch Friendly:** Full mouse, trackpad, and touch support with pinch-to-zoom, wheel zoom, marquee multi-selection, alignment tools, and double-click/double-tap inline editing.
* 🌍 **Multilingual:** Instant switching between **English**, **Italian**, **Spanish**, and **French**.
* 💾 **Local Projects & Exports:** Manage multiple projects in `localStorage`, import/export single or batched **JSON** files, and export pages as high-res **PNG** or multi-page **PDF**.

## 🧩 Built-In Component Library (27 Elements)

| Category | Elements |
| :--- | :--- |
| **Base** | Box, Label, Heading (H1/H2/H3), Scribble, Image Placeholder, Line |
| **Shapes** | Circle, Diamond, Arrow (single/double/dashed), Line |
| **Forms** | Button, Input, Textarea, Checkbox, Radio (grouped), Dropdown, Toggle, Slider, Progress Bar |
| **UI** | Table (editable cells, header, zebra, row select), Navbar (with burger toggle), Card, Alert (`info`/`warn`/`error`), Tabs (with linked content panels & conditional visibility), Icons (11 built-in) |
| **Devices** | Browser Window (back/fwd/home/URL bar), Phone (notch & status bar), Tablet |

## ⌨️ Shortcuts & Controls

* **Drag & Drop:** Move elements from the palette or library onto the canvas.
* **Drag on Empty Space:** Marquee multi-selection (`Shift` + click to add/remove).
* **Double-Click / Double-Tap:** Edit text inline (or edit individual table cells).
* **Hold `Space` + Drag** (or middle mouse button): Pan the canvas.
* **Mouse Wheel / Two-Finger Pinch:** Zoom in and out.
* **`Ctrl/Cmd + Z` / `Ctrl/Cmd + Y`:** Undo / Redo (up to 80 steps).
* **`Ctrl/Cmd + D`:** Duplicate selection.
* **`Delete` / `Backspace`:** Delete selected elements.
* **Arrow Keys** (`Shift` for 10px steps): Nudge elements.
* **Double-Click Page Tab:** Rename page.

## 🚀 Getting Started

1. Download `kwframedesk.html` (or clone this repository).
2. Double-click `kwframedesk.html` to open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Start sketching and prototyping immediately—a sample multi-page project is loaded on first launch.

> **Note:** An internet connection is only needed to load the **Balsamiq Sans** font from Google Fonts and **jsPDF** (`v2.5.1`) from CDN for PDF export.

## 🧰 Tech Stack

* **Core:** Vanilla HTML5, CSS3, ES6+ JavaScript, and HTML5 2D Canvas API
* **Typography:** [Balsamiq Sans](https://fonts.google.com/specimen/Balsamiq+Sans) (Google Fonts)
* **PDF Export:** [jsPDF](https://github.com/parallax/jsPDF) (`v2.5.1`)
* **Storage:** Browser `localStorage` + JSON import/export

## 🔒 Privacy & License

All wireframes and project data are stored and processed **100% locally** in your browser with zero server uploads or tracking.

This project is open source and available under the [MIT License](LICENSE).