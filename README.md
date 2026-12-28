# SC PLab Studio Pro

A single-file, browser-based **PixelLab (`.plp` / `.zip`)** project editor built with vanilla HTML, CSS, and JavaScript. It reads the archive's `data.plab` (`objectsBundle`, `objectsIds`) and `res` assets so you can inspect, edit, reorder, and export templates directly in the browser.

## Key Features
- **PLP / ZIP Import & Export:** Load `.plp` or `.zip` archives via **JSZip**, edit layers, and repackage `data.plab` into `SC_PLab_edited.plp` (preserving `objectsIds`, `objectsBundle`, and `res` entries).
- **Canvas & Layer Controls:** Drag, resize, and rotate objects on the stage; add Text, Rectangle, Circle, or Image elements; duplicate, delete, lock/unlock, hide/show, copy/paste (`Ctrl/Cmd+C/V`), nudge with Arrow keys (`Shift` for 10px), and reorder layers (front, back, step up/down, or layer buttons).
- **Text & Properties Editing:** Double-click (or press `Enter` on) text layers for inline editing, or adjust X/Y, width/height, rotation, font size, color, opacity, font family, bold, italic, visibility, and lock state in the right panel.
- **Image Tools:** Crop with an interactive frame (including re-opening `scCropSrc` when available), rotate 90°, and flip horizontally or vertically, storing updated PNGs back into the archive.
- **History & Viewport:** 35-step Undo/Redo (`Ctrl/Cmd+Z` / `Ctrl/Cmd+Y`), Fit view, zoom controls, vertical canvas scroll buttons, and **html2canvas** export to PNG (2x) or JPG.

## Tech Stack
- HTML5, CSS3, and Vanilla JavaScript (single-file `index.html`)
- [JSZip](https://stuk.github.io/jszip/) (3.10.1) for archive reading/writing
- [html2canvas](https://html2canvas.hertzen.com/) (1.4.1) for PNG/JPG rendering

## Usage
1. Clone or download the repository.
2. Open `index.html` in a modern web browser (internet access is required on first load for the JSZip and html2canvas CDN scripts).
3. Click **Open PLP**, select a `.plp` or `.zip` file, edit layers, and use **Save PLP**, **Export PNG**, or **Export JPG**.

## Notes & Limitations
- Proprietary PixelLab effects, shaders, and complex styling may render differently in a browser than in the mobile app; saving aims to keep archive structure and untouched properties intact.
- Large archives or strict browser CORS/blob rules can affect `html2canvas` exports.

## License
Add your preferred license (for example, MIT) before publishing.


## Author & Contact
- **Creator:** Sopno Chakrobortty (`SC_Sopno`)
- **Location:** Jhenaidah,Bangladesh
- **Facebook:** https://facebook.com/SopnoChakrobortty
- **YouTube:** https://youtube.com/@SC_Sopno
- **Instagram:** https://instagram.com/sc_sopno
- **Email:** sopnochakrobortty@gmail.com
