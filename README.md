# Storybook Viewer

An interactive, page-flipping reader for Gemini-style storybook PDFs — like Google's
own book reader, but running entirely in your browser.

**Live:** https://amims71.github.io/storybook/

## Use it

1. Open the live link (or `index.html` locally).
2. Click **Open PDF** (or drag a PDF onto the page) and pick your storybook.
3. Turn pages by dragging a corner, clicking the sides, or using the **← →** keys.

Nothing is uploaded — the PDF is read and rendered locally in your browser.

## How it works

- **PDF.js** renders each PDF page to a canvas.
- Page 1 is treated as the **cover** and auto-cropped to its artwork.
- Pages 2…N are story spreads: the left half becomes an **illustration leaf** and the
  right half a **text leaf**, so every picture sits beside its own text — just like the
  original reader.
- **StPageFlip** provides the realistic drag-to-curl page turns.

Both libraries load from a CDN, so the single `index.html` is all you need.
