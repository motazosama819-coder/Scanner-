# Codebeam — Scan Station

A barcode & QR code scanner that runs entirely in the browser. No server, no upload — every decode happens on-device.

**Live demo:** `https://<your-username>.github.io/scanner/` (update after enabling Pages)

## Features

- **Upload & scan** — drag/drop or browse multiple images at once
- **Live camera scan** — continuous scanning with a debounced read loop so duplicate codes don't flood the log
- **Formats supported** — QR, EAN-13/8, Code 128/39/93, UPC-A/E, ITF, Codabar, Data Matrix
- **Scan log** — every decode recorded with code, format, source, and timestamp
- **Export** — copy any code, copy all, or export the full log as CSV

## Tech

- Single static `index.html` — no build step, no dependencies to install
- Decoding powered by [html5-qrcode](https://github.com/mebjas/html5-qrcode) (ZXing-based), loaded via CDN
- Camera access requires HTTPS (GitHub Pages provides this automatically)

## Running locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying

1. Push this repo to GitHub
2. Repo → Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)`
3. Live in a minute or two at `https://<your-username>.github.io/<repo-name>/`

## Roadmap ideas

- Invoice/spreadsheet matching (upload CSV/Excel, match scanned barcodes against it)
- Multi-page PDF scanning
- Image preprocessing (crop, contrast, sharpen) for low-quality photos
