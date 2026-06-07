# ConstructQ – Drawings & Documents Platform

> **Procure · Connect · Construct**

A browser-based drawing and document management platform inspired by Procore and Aconex. No server or installation required — runs entirely in the browser.

---

## Features

### Drawings
- Upload PDFs, PNG, JPG, SVG, DWG, DXF
- **Multi-page PDF auto-split** — each page becomes an individual drawing entry
- **AI scanning** — Claude AI reads the title block and pre-fills Drawing Type, Number, Name, Revision, and Date
- Drawing register with search, filter by type, and sortable columns
- Online viewer with page navigation and zoom
- Download individual drawings

### Documents
- Upload PDF, Word, Excel, PowerPoint, images, and text files
- **AI scanning** — Claude AI extracts Document Name, Category, Reference No., Revision, and Date
- Document register with search, filter by category, and sortable columns
- Online viewer and download

### General
- All data stored in browser localStorage (no backend needed)
- ConstructQ slate & orange branding

---

## AI Setup

The AI scanning feature uses the [Anthropic Claude API](https://console.anthropic.com/).

1. Click **AI Settings** in the top-right header
2. Paste your Anthropic API key (`sk-ant-…`)
3. Choose your model — Haiku 4.5 (fast) or Sonnet 4.6 (more accurate)
4. Your key is stored in your browser only and is never sent anywhere except Anthropic's API

---

## Getting Started

### Option A — Open locally
Simply open `index.html` in any modern browser. No install needed.

### Option B — Host on GitHub Pages
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your site will be live at `https://YOUR-USERNAME.github.io/constructq/`

---

## Tech Stack

| Component | Library |
|-----------|---------|
| PDF rendering & splitting | [PDF.js 3.11](https://mozilla.github.io/pdf.js/) |
| AI scanning | [Anthropic Claude API](https://docs.anthropic.com/) |
| Storage | Browser localStorage |
| Framework | Vanilla HTML / CSS / JS |

---

## Drawing Fields

| Field | Required | Notes |
|-------|----------|-------|
| Drawing Type | Yes | Architectural, Structural, Civil, Mechanical, Electrical, Plumbing, Fire Protection, Landscape, Survey, As-Built, Shop Drawing, Other |
| Drawing Number | Yes | e.g. A-101, SK-01 |
| Drawing Name | Yes | e.g. Ground Floor Plan |
| Revision | No | e.g. A, Rev 1, P1 |
| Drawing Date | Yes | Date on the drawing |
| Upload Date | No | Auto-fills to today |

---

## License

MIT — free to use and modify.
