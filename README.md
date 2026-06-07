# ConstructQ – Drawings & Documents Platform

> **Procure · Connect · Construct**

A browser-based drawing and document management platform inspired by Procore and Aconex.  
No server or installation required — runs entirely in the browser as a single HTML file.

---

## Live Demo

> Deploy to GitHub Pages and your URL will be:  
> `https://YOUR-USERNAME.github.io/constructq/`

---

## Features

### Drawings Tab
| Feature | Detail |
|---------|--------|
| **Upload** | PDF, PNG, JPG, SVG, DWG, DXF |
| **Multi-page PDF split** | Each page is automatically split into an individual drawing entry |
| **AI scanning** | Claude AI reads the title block and pre-fills all metadata fields |
| **Full-window viewer** | Full-screen PDF and image viewer with dark chrome toolbar |
| **Zoom** | Mouse-wheel zoom, − / + buttons, Fit Width, Fit Page, live % readout |
| **Page navigation** | Prev / Next page controls for multi-page PDFs |
| **Edit after upload** | Pencil icon opens a pre-filled edit modal for any drawing |
| **Drawing register** | Searchable, filterable, sortable table of all drawings |
| **Download** | Download any drawing directly from the register |

### Documents Tab
| Feature | Detail |
|---------|--------|
| **Upload** | PDF, Word, Excel, PowerPoint, images, TXT |
| **AI scanning** | Claude AI extracts Document Name, Category, Reference, Revision, Date |
| **Full-window viewer** | Same full-screen viewer with zoom controls |
| **Edit after upload** | Pencil icon opens a pre-filled edit modal for any document |
| **Document register** | Searchable, filterable by category, sortable |
| **Download** | Download any document from the register |

### Drawing Metadata Fields
| Field | Required |
|-------|----------|
| Drawing Type | Yes |
| Drawing Number | Yes |
| Drawing Name | Yes |
| Revision | No |
| Drawing Date | Yes |
| Upload Date | Auto-fills to today |

**Drawing Types:** Architectural, Structural, Civil, Mechanical, Electrical, Plumbing, Fire Protection, Landscape, Survey, As-Built, Shop Drawing, Other

---

## AI Setup

AI scanning uses the [Anthropic Claude API](https://console.anthropic.com/) — called directly from your browser.

1. Click **AI Settings** in the top-right header
2. Paste your Anthropic API key (`sk-ant-…`)
3. Choose model — **Haiku 4.5** (fast, ~$0.001/scan) or **Sonnet 4.6** (higher accuracy)
4. Your key is stored in your browser only — never sent anywhere except Anthropic's API

### How AI Scanning Works
- **Drawings:** Renders each PDF page to a canvas image and sends it to Claude, which reads the title block and returns Drawing Type, Number, Name, Revision, and Date as JSON
- **Documents:** Renders page 1 of a PDF (or uses the image directly) and extracts Document Name, Category, Reference No., Revision, and Date
- AI-filled fields are highlighted purple so you can see and correct any extractions before saving

---

## Getting Started

### Option A — Open locally
Open `index.html` in any modern browser. No install or server needed.

### Option B — GitHub Pages (free hosting)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch** → `main` → `/ (root)` → **Save**
4. Live at `https://YOUR-USERNAME.github.io/constructq/` within ~60 seconds

---

## Tech Stack

| Component | Library / Approach |
|-----------|--------------------|
| PDF rendering & page splitting | [PDF.js 3.11](https://mozilla.github.io/pdf.js/) via CDN |
| AI metadata extraction | [Anthropic Claude API](https://docs.anthropic.com/) (direct browser fetch) |
| Data persistence | Browser `localStorage` |
| Framework | Vanilla HTML / CSS / JavaScript — zero dependencies to install |

---

## Storage Note

Files are stored as base64 in `localStorage` (typically 5–10 MB limit per browser).  
For large files or multi-user access a backend with file storage (e.g. Node + S3) would be the next step.

---

## License

MIT — free to use and modify.
