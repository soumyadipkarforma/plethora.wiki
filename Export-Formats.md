# 📄 Export Formats

> Five output formats — from quick text dumps to polished PDF reports.

---

## Overview

| Format | Extension | Use Case | Contains |
|--------|-----------|----------|----------|
| **TXT** | `.txt` | Quick reading, terminal | Plain text, bordered layout |
| **Markdown** | `.md` | GitHub, Notion, Obsidian | Headers, lists, tables, links |
| **HTML** | `.html` | Browser viewing, archiving | Self-contained dark-themed page |
| **JSON** | `.json` | Data processing, scripting | Raw structured data |
| **PDF** | `.pdf` | Formal reports, sharing | Watermarked document |

All formats include the watermark: **"Plethora — made by Soumyadip Karforma"**

---

## TXT (Plain Text)

Best for terminal viewing, quick copy-paste, and piping to other tools.

```
============================================================
 HIGH-DETAIL REPORT
 Query: quantum computing
 Date:  2026-03-01 15:30
 Results: 10
 Pages scraped: 10
 Sub-pages scraped: 18
 Plethora — made by Soumyadip Karforma
============================================================

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  [1] Quantum Computing - Wikipedia
  URL: https://en.wikipedia.org/wiki/Quantum_computing
  Meta: A quantum computer is a computer that exploits...

    • Overview
      • History
      • Principles
    ...
```

**CLI:** `python scrape.py "query" -f txt`
**Web:** Click the **TXT** export button

---

## Markdown

Best for documentation tools (GitHub, Notion, Obsidian, MkDocs).

```markdown
# HIGH-Detail Report

- **Query:** quantum computing
- **Date:** 2026-03-01 15:30
- **Results:** 10

*Plethora — made by Soumyadip Karforma*

---

## 1. Quantum Computing - Wikipedia
🔗 https://en.wikipedia.org/wiki/Quantum_computing

*A quantum computer is a computer that exploits quantum mechanics...*

### Structure
- Overview
  - History
  - Principles
...
```

**CLI:** `python scrape.py "query" -f md`
**Web:** Click the **MD** export button

---

## HTML

Self-contained dark-themed HTML page with CSS included inline. Opens in any browser.

Features:
- 🎨 Dark theme matching the Plethora web app aesthetic
- 📱 Responsive layout (works on mobile)
- 🔗 Clickable links to original sources
- 🏷️ Color-coded badges for report level
- 📋 Collapsible sections for headings and sub-pages
- ✨ Watermark footer

**CLI:** `python scrape.py "query" -f html`
**Web:** Click the **HTML** export button

---

## JSON

Raw structured data dump — ideal for processing with scripts or loading into databases.

```json
{
  "watermark": "Plethora — made by Soumyadip Karforma",
  "query": "quantum computing",
  "level": "high",
  "date": "2026-03-01T15:30:00",
  "search_results": [
    {
      "title": "Quantum Computing - Wikipedia",
      "url": "https://en.wikipedia.org/wiki/Quantum_computing",
      "snippet": "A quantum computer is..."
    }
  ],
  "pages": [
    {
      "url": "https://en.wikipedia.org/wiki/Quantum_computing",
      "title": "Quantum Computing - Wikipedia",
      "meta_description": "...",
      "headings": [
        { "level": 1, "text": "Quantum computing" },
        { "level": 2, "text": "Overview" }
      ],
      "text": "Full extracted text...",
      "lists": [...],
      "tables": [...],
      "images": [...],
      "links": [...]
    }
  ],
  "subpages": {
    "https://en.wikipedia.org/wiki/Quantum_computing": [
      { "url": "...", "title": "...", "text": "..." }
    ]
  }
}
```

**CLI:** `python scrape.py "query" -f json`
**Web:** Click the **JSON** export button

---

## PDF

Formal document with header/footer watermarks on every page.

Features:
- 📝 Report title with level badge
- 📅 Date, result count, page/sub-page stats
- 🔗 Blue-colored URLs
- 📖 Automatic page breaks
- 🏷️ Watermark on every page header and footer
- 📄 Page numbering: "Page X/Y"

**CLI:** `python scrape.py "query" -f pdf`
**Web:** Click the **PDF** export button

### PDF Technical Notes

**CLI (Python):** Uses `fpdf2` library. Characters outside latin-1 range are replaced (em-dash → `?`). The `WatermarkedPDF` subclass overrides `header()` and `footer()` to add watermarks.

**Web App:** Uses `jsPDF` for client-side generation. Supports full Unicode. Manual page break calculations ensure content flows correctly.

---

## Export All Formats

Generate all 5 formats in a single command:

```bash
python scrape.py "your query" --level high --format all
```

Output:
```
reports/
├── your_query_high_20260301_153000.txt
├── your_query_high_20260301_153000.md
├── your_query_high_20260301_153000.html
├── your_query_high_20260301_153000.json
└── your_query_high_20260301_153000.pdf
```
