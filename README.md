# PDF-CONVERTER — Image & PDF Converter

A single-page, browser-based converter tool (titled "Image & PDF Converter") in one HTML file. Its own page description says it converts images to PDF and PDFs to images — a free, fast tool that runs entirely in the browser using CDN JavaScript libraries, with no server or build step.

## What it does

- Convert images to a PDF (using jsPDF)
- Extract/convert PDF pages to images
- Image compression before conversion (Compressor.js)
- Drag-to-reorder files (SortableJS)
- Download results bundled as a ZIP (JSZip)
- Animated interface touches (GSAP, Tailwind CSS via CDN)

## Tech stack

- Single HTML file: `index (1).html`
- Tailwind CSS (CDN), GSAP (CDN)
- jsPDF, Compressor.js, SortableJS, JSZip and pdf2pic — all loaded from CDN
- Google Fonts (Poppins / Inter)
- No build step, no dependencies to install

## How to run

```bash
git clone https://github.com/ApnaShashank/PDF-CONVERTER.git
cd PDF-CONVERTER
```

Then open `index (1).html` in a browser, or serve the folder:

```bash
npx serve .
```

An internet connection is needed because the libraries load from CDNs.

## Project structure

- `index (1).html` — the complete converter app (markup, styles and scripts, plus CDN library includes)

## Author

**Shashank Gupta** — [GitHub](https://github.com/ApnaShashank) · [Portfolio](https://shashankqoder.vercel.app)
