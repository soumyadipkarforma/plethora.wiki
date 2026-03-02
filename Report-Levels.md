# 📊 Report Levels

> Choose your depth: quick scan, balanced research, or full deep-dive.

---

## Overview

| Level | Speed | Pages Visited | Sub-pages | Text Extracted | Best For |
|-------|-------|--------------|-----------|---------------|----------|
| **Low** | ⚡ ~1s | None | None | Snippets only | Quick fact-check, link collection |
| **Medium** | 🔄 ~5–15s | All results | None | 500 chars/page | General research, overview |
| **High** | 🔬 ~15–60s | All results | Up to 5/page | 2000 chars/page | Deep research, comprehensive reports |

---

## Low Level

**What it does:** Returns search result titles, URLs, and snippets directly from DuckDuckGo. Does **not** visit any websites.

**What you get:**
- ✅ Page title
- ✅ URL
- ✅ Search snippet (~150 chars)
- ❌ No page content
- ❌ No headings
- ❌ No sub-pages

**When to use:**
- Quick lookups ("What is the capital of Iceland?")
- Collecting links for later reading
- When speed matters more than depth

**Example output (TXT):**
```
  1. Reykjavik - Wikipedia
     https://en.wikipedia.org/wiki/Reykjavik
     Reykjavik is the capital and largest city of Iceland...
```

---

## Medium Level

**What it does:** Visits each result page. Extracts headings, meta descriptions, and a preview of the content (up to 500 characters).

**What you get:**
- ✅ Everything from Low
- ✅ Meta description
- ✅ Page headings (up to 8)
- ✅ Content preview (500 chars)
- ✅ Lists (up to 3 per page, 5 items each)
- ❌ No full content
- ❌ No images
- ❌ No sub-pages

**When to use:**
- Research topics where you need to understand page structure
- Finding the most relevant pages before diving deeper
- Balanced speed vs. detail

**Example output (TXT):**
```
──────────────────────────────────────────────────────────
  [1] Climate Change - NASA
  URL: https://climate.nasa.gov/
  Meta: NASA's resource on climate change and global warming...

    • Evidence
    • Causes
    • Effects
    • Solutions
    • FAQ

  ── Content Preview ──
  Climate change is a long-term shift in temperatures and weather
  patterns. Since the 1800s, human activities have been the main
  driver of climate change, primarily due to the burning of fossil
  fuels like coal, oil, and gas...
```

---

## High Level

**What it does:** Deep scrape. Visits all result pages AND follows internal links to scrape sub-pages. Extracts full content, images, and link data.

**What you get:**
- ✅ Everything from Medium
- ✅ Full page content (up to 2000 chars)
- ✅ All headings (unlimited)
- ✅ Image references (up to 5)
- ✅ Sub-page content (up to 800 chars each)
- ✅ All lists and tables

**When to use:**
- Comprehensive research for reports or papers
- When you need to extract and archive full content
- Building knowledge bases or datasets
- Investigative research

**Sub-page scraping:**
- Follows internal links from each result page (same domain only)
- Filters out junk links (login, signup, media files, anchors)
- Default: 2 sub-pages per result (configurable up to 5)

**Example output (TXT):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  [1] Quantum Computing - MIT Technology Review
  URL: https://www.technologyreview.com/quantum-computing/
  Meta: The latest news, analysis, and breakthroughs in quantum computing...

    • What Is Quantum Computing?
      • How Qubits Work
      • Quantum Supremacy
    • Latest Developments
      • IBM Eagle Processor
      • Google Sycamore
    • Applications

  ── Content ──
  Quantum computing harnesses the phenomena of quantum mechanics to
  deliver a huge leap forward in computation. It uses quantum bits,
  or qubits, which can exist in multiple states simultaneously...
  [full content up to 2000 chars]

  🖼 Quantum processor chip — https://cdn.technologyreview.com/...

  ── Sub-pages (2) ──
    ┌ Sub-page 1: What Are Qubits? - MIT Technology Review
    │ URL: https://www.technologyreview.com/quantum-computing/qubits/
    │ A qubit is the quantum version of a classical bit. Unlike classical
    │ bits which can be 0 or 1, qubits can exist in a superposition...
    └────────────────────────────────────────
```

---

## Text Caps Summary

| Content | Low | Medium | High |
|---------|-----|--------|------|
| Main text | 0 | 500 chars | 2000 chars |
| Sub-page text | N/A | N/A | 800 chars |
| Headings | 0 | 8 max | Unlimited |
| Lists | 0 | 3 lists × 5 items | All |
| Images | 0 | 0 | 5 per page |
| Tables | 0 | 2 per page | All |
