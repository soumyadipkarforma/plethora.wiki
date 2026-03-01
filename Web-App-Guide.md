# 🌐 Web App Guide

> Search the web, extract content, and export reports — all from your browser.

---

## Access

**→ [soumyadipkarforma.github.io/plethora](https://soumyadipkarforma.github.io/plethora/)**

No installation, no accounts (Puter.js may prompt a free sign-in on first use), no setup.

---

## Interface Overview

The web app has a clean, dark-themed interface with these sections:

```
┌──────────────────────────────────────┐
│  🔍 Plethora              [GitHub]   │  ← Header
├──────────────────────────────────────┤
│                                      │
│     Deep Web Research Engine         │  ← Hero
│     Zero noise. Full control.        │
│                                      │
├──────────────────────────────────────┤
│  [Search box........................] │
│  Level: ○ Low  ● Medium  ○ High     │  ← Search Controls
│  Results: ████████░░ 25             │
│  Sub-pages: ██░░░░░░░░ 2           │
│          [ 🔍 Search ]              │
├──────────────────────────────────────┤
│                                      │
│  📄 Result 1                        │
│  📄 Result 2                        │  ← Results (after search)
│  📄 Result 3                        │
│  [TXT] [MD] [JSON] [HTML] [PDF]     │
│                                      │
├──────────────────────────────────────┤
│  Features | Why Plethora | Support   │  ← Info Sections
├──────────────────────────────────────┤
│  Footer + Social Links               │
└──────────────────────────────────────┘
```

---

## How to Search

### 1. Enter Your Query

Type any search query into the search box. Examples:
- `artificial intelligence breakthroughs 2026`
- `best python libraries for data science`
- `how does photosynthesis work`

### 2. Choose a Detail Level

| Level | Speed | What You Get |
|-------|-------|-------------|
| **Low** | ⚡ Fastest | Titles + snippets from search results. No page visits. |
| **Medium** | 🔄 Balanced | + Page headings, meta descriptions, partial content |
| **High** | 🔬 Deepest | + Full page text, lists, images, links, sub-page scraping |

### 3. Adjust Result Count

Use the **Results** slider to choose how many search results to fetch:
- **Minimum:** 1
- **Default:** 10
- **Maximum:** 100

> 💡 More results = longer search time. For quick lookups, 5–10 is ideal. For comprehensive research, go up to 50–100.

### 4. Adjust Sub-pages (High Level)

When using **High** level, the **Sub-pages** slider controls how many linked pages to scrape from each result:
- **Range:** 0–5
- **Default:** 2

### 5. Hit Search

Click the **Search** button. A progress bar shows real-time status:
- Page count being scraped
- Percentage completion
- Estimated results processed

---

## Reading Results

Each result card shows:

**All levels:**
- 🔗 Title (clickable link to original page)
- 📝 Snippet from search results

**Medium level adds:**
- 📋 Meta description
- 📰 Page headings (h1–h3)
- 📄 Content preview (first ~500 characters)

**High level adds:**
- 📄 Full page content (up to 2000 characters)
- 🔗 Extracted links
- 📸 Image references
- 📑 Sub-page content (scraped linked pages)

---

## Exporting Results

After a search completes, five export buttons appear at the top of results:

| Button | Format | Best For |
|--------|--------|----------|
| **TXT** | Plain text | Quick reading, sharing, pasting |
| **MD** | Markdown | GitHub, Notion, Obsidian, technical docs |
| **JSON** | JSON | Data processing, scripting, APIs |
| **HTML** | HTML page | Browser viewing, archiving, printing |
| **PDF** | PDF document | Formal reports, offline reading, sharing |

All exports include the **"Plethora — made by Soumyadip Karforma"** watermark.

### PDF Details

- Generated client-side using **jsPDF**
- Dark header with report title
- Automatic page breaks with watermark on each page
- Contains all scraped data for the selected level

---

## How It Works Behind the Scenes

```
Your Browser
    │
    ├─ 1. You type a query
    │
    ├─ 2. Plethora calls DuckDuckGo HTML API via puter.net.fetch()
    │     (no CORS issues, no third-party proxies)
    │
    ├─ 3. Parses search results (titles, URLs, snippets)
    │
    ├─ 4. For Medium/High: fetches each result page
    │     (batched, 6 concurrent requests, 15s timeout)
    │
    ├─ 5. Extracts content (headings, text, links, images)
    │     Strips noise (ads, nav, scripts, tracking)
    │     Cleans text (control chars, Wikipedia markup, symbols)
    │
    ├─ 6. For High: follows links to sub-pages, repeats extraction
    │
    └─ 7. Renders results in the UI + enables export
```

**Everything runs in your browser.** No data is sent to any server (except the pages you're scraping). Your searches are private.

---

## Performance Tips

- **Use Low level** for quick fact-checking (returns in <2 seconds)
- **Keep results under 25** for Medium level (5–10 seconds)
- **High level with 100 results** can take 30–60 seconds — use for thorough research
- **Puter.js** handles the networking — if it's slow, check your internet connection
- If a page times out (15 seconds), it's skipped — the rest of your results still appear

---

## Browser Compatibility

| Browser | Supported |
|---------|-----------|
| Chrome / Chromium | ✅ |
| Firefox | ✅ |
| Safari | ✅ |
| Edge | ✅ |
| Mobile browsers | ✅ (responsive design) |

> Requires JavaScript enabled and a connection to Puter.js CDN.
