# ID Xerox Sheet (A4 Composer)

A lightweight, 100% offline, single-file web app for cropping photos of ID cards (Aadhaar, PAN, Voter ID, Driving License, etc.) and arranging them cleanly on a standard **A4 sheet**—just like a photocopy shop printout.

## Why?

When people share phone photos of their IDs over WhatsApp, printing them directly blows them up to a full page or splits the front and back across two sheets. Instead of manually cropping and pasting in Paint or Word, **ID Xerox Sheet** lets you trace the 4 corners of each ID, arrange them on a true-to-scale A4 sheet, and export a print-ready PDF in seconds.

## Features

* **100% Offline & Private:** Zero servers, zero external libraries, zero network calls. Everything runs in browser memory and clears when you close the tab.
* **Zero Image Modification:** No filters, no color adjustments, and no perspective warping. Only 4-point polygon cropping (masking the outside area to pure white) and 90° rotation.
* **4-Point Corner Cropper with Magnifier Loupe:** Easily trace crooked phone photos on both desktop and mobile touchscreens.
* **True-to-Scale A4 Sheet (`210 × 297 mm`):**
  * Drag to position and corner-drag to resize with locked aspect ratio.
  * One-click **Stack Vertically** and **Side by Side** presets.
  * Quick size buttons for **100% Standard ID Size (85.6 mm)**, **115% (98.4 mm)**, and **128% (110 mm)**.
  * Non-destructive **Re-crop** at any time.
* **Fast Intake:** Supports file picker, drag-and-drop, and `Ctrl+V` clipboard paste (great for copying directly from WhatsApp Web).
* **Zero-Dependency Native PDF Export & Direct Print:** Generates a compact, print-ready A4 PDF directly in vanilla JavaScript (saved as `IDSheet-A4-YYYY-MM-DD-HHMMSS.pdf`, with Web Share support on compatible devices), or prints straight from the browser.

## Usage

No build step or installation required:

1. Download `img-to-a4.html`.
2. Double-click it to open in any modern browser (Chrome, Edge, Safari, Firefox) on desktop or mobile.
3. Add your ID photos, drag the 4 corner handles, arrange on the A4 sheet, and click **Download PDF** or **Print A4**.

### Hosting on GitHub Pages

1. Push `img-to-a4.html` and `readme.md` to a GitHub repository (rename `img-to-a4.html` to `index.html` if you want it served at the root Pages URL, otherwise open `.../img-to-a4.html`).
2. Go to **Settings → Pages**, select your main branch, and save.
3. Bookmark the live URL on your phone and desktop—once loaded in a tab, it works completely offline.

## License

MIT