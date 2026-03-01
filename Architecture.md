# 🏗️ Architecture

> How Plethora works under the hood — from search query to final report.

---

## High-Level Flow

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│  User Input  │────▶│  Web Search   │────▶│  Page Scrape │────▶│  Report Gen  │
│  (query +    │     │  (DuckDuckGo  │     │  (extract    │     │  (format +   │
│   options)   │     │   HTML API)   │     │   content)   │     │   export)    │
└─────────────┘     └──────────────┘     └─────────────┘     └──────────────┘
                           │                     │
                           ▼                     ▼
                    ┌──────────────┐     ┌─────────────┐
                    │  URL Results  │     │  Sub-pages   │
                    │  (title, url, │     │  (level=high │
                    │   snippet)   │     │   only)      │
                    └──────────────┘     └─────────────┘
```

---

## Search Layer

Plethora uses **DuckDuckGo's HTML endpoint** for web search — no API keys, no rate limits, no tracking.

### Why DuckDuckGo?

| Search Engine | API Key? | Rate Limit | Tracking | Works? |
|--------------|----------|------------|----------|--------|
| Google | Required (paid) | Strict | Heavy | ❌ Blocks scrapers |
| Bing | Required | Moderate | Yes | ❌ Complex auth |
| DuckDuckGo HTML | None | Lenient | None | ✅ Perfect |

### How Search Works

```
GET https://html.duckduckgo.com/html/?q={query}
```

**Pagination:** DuckDuckGo returns ~20 results per page. For more:
```
Page 1: ?q={query}
Page 2: ?q={query}&s=20&dc=21
Page 3: ?q={query}&s=40&dc=41
Page 4: ?q={query}&s=60&dc=61
Page 5: ?q={query}&s=80&dc=81
```

**URL Extraction:** DuckDuckGo wraps results in redirect URLs. Plethora extracts real URLs from the `uddg=` query parameter:
```
/l/?uddg=https%3A%2F%2Fexample.com%2Farticle&...
       ↓
https://example.com/article
```

**Selectors:**
- Result links: `.result__a`
- Snippets: `.result__snippet`

---

## Scraping Layer

### Content Extraction Strategy

When scraping a page, Plethora targets **content containers** in priority order:

1. `article` — blog posts, news articles
2. `main` — main content area
3. `.mw-parser-output` — Wikipedia articles
4. `body` — fallback

### What Gets Extracted

| Element | Extracted As |
|---------|-------------|
| `<title>` | Page title |
| `<meta name="description">` | Meta description |
| `<h1>` – `<h6>` | Headings (with level number) |
| `<p>`, text nodes | Body text (cleaned) |
| `<ul>`, `<ol>` | Lists (as bullet text) |
| `<a href>` | Links (up to 20 per page) |
| `<img>` | Images (alt text + src) |
| `<table>` | Table data (as text grid) |

### What Gets Removed

Plethora strips noise before extraction:

- `<script>`, `<style>`, `<noscript>` tags
- `<nav>`, `<footer>`, `<header>` elements
- `.sidebar`, `.ad`, `.advertisement`, `.promo` classes
- `.infobox` tables (Wikipedia metadata boxes)
- Cookie consent banners
- Social share widgets

### Text Cleaning (`cleanText`)

All extracted text passes through the `cleanText()` pipeline:

```
Input: "Hello\u200B world  [edit] [1,2]  {{citation}}  ||||  ►►►  .......  "
                  ↓
Step 1: Strip control characters (0x00-0x1F, 0x7F)
Step 2: Replace non-breaking spaces → regular spaces
Step 3: Remove zero-width & invisible Unicode characters
Step 4: Remove Wikipedia bracket refs: [edit], [citation needed], [1,2]
Step 5: Remove template markup: {{...}}
Step 6: Replace table separators: | → space
Step 7: Remove repeated symbols: ►►►, ●●●, ■■■
Step 8: Collapse excessive dots: ....... → ...
Step 9: Normalize whitespace: multiple spaces → single space
                  ↓
Output: "Hello world"
```

---

## Concurrency Model

### CLI (Python)

```python
ThreadPoolExecutor(max_workers=4)  # Default, configurable via --workers
```

- Per-domain rate limiting (1 second minimum between requests to same domain)
- Thread-safe robots.txt cache with `threading.Lock`
- Polite scraping: respects `robots.txt`, backs off on 429 responses

### Web App (JavaScript)

```javascript
// Batch processing with concurrency limit
const BATCH_SIZE = 6  // Max 6 concurrent fetches
```

- Uses `puter.net.fetch()` for CORS-free requests
- `AbortController` with configurable timeouts (8-15 seconds)
- Promise-based batching: processes URLs in groups of 6

### AI Chat (Beta)

```
User Query → webSearch() → searchDuckDuckGo() + scrapePagesBatch()
                                      ↓
                              Scraped Context
                                      ↓
                         puter.ai.chat(model, context + query)
                                      ↓
                              Streaming Response
```

---

## Branch Architecture

Each branch is **completely independent** — no shared files, no cross-dependencies:

```
main
├── src/
│   ├── scraper.py        # Core scraping engine (Python)
│   ├── scrape.py         # CLI interface
│   └── formatter.py      # Report generation (5 formats)
├── scrape-low/med/high   # Shell wrappers
├── *-setup               # Platform installers
└── README.md

website
├── src/
│   ├── scraper.js        # Core scraping engine (JavaScript)
│   ├── App.jsx           # React app root
│   └── components/       # UI components
├── docs/                 # GitHub Pages output
│   ├── index.html        # Main site
│   └── beta/             # Beta site (synced from website-beta)
├── index.html            # Entry point (+ Puter.js)
└── vite.config.js        # base: '/plethora/'

website-beta
├── src/
│   ├── scraper.js        # Same scraping engine
│   ├── App.jsx           # + Hash routing (#/chat)
│   └── components/
│       ├── AiChat.jsx    # AI chat with web scraping
│       └── ...           # Same UI components
├── docs/                 # Beta build output
├── index.html            # + Puter.js (AI + networking)
└── vite.config.js        # base: '/plethora/beta/'

pypi-package
├── plethora/             # Python package source
├── pyproject.toml        # Package metadata
└── README.md
```

---

## Network Layer

### CORS-Free Fetching (Web)

The web app uses **Puter.js** (`puter.net.fetch`) to bypass browser CORS restrictions:

```javascript
// Old approach (unreliable — third-party CORS proxies)
fetch(`https://api.allorigins.win/raw?url=${encodeURIComponent(url)}`)

// New approach (reliable — user's own Puter session)
puter.net.fetch(url, { signal: controller.signal })
```

**Why Puter.js?**
- No third-party proxy dependencies
- Uses the user's own network session
- Standard `Response` object — drop-in replacement for `fetch()`
- Supports `AbortController` signals for timeouts
- Free tier available

### Retry Logic (CLI)

```python
HTTPAdapter(max_retries=Retry(
    total=3,
    backoff_factor=1,           # 1s, 2s, 4s delays
    status_forcelist=[429, 500, 502, 503, 504]
))
```

---

## Report Generation

Reports flow through a formatter pipeline:

```
Scraped Data → Level Filter → Format Engine → File Output
                   │
                   ├── Low:    titles + snippets only
                   ├── Medium: + headings, meta, partial text
                   └── High:   + full text, lists, images, sub-pages
```

All reports include the watermark: **"Plethora — made by Soumyadip Karforma"**

See [Export Formats](Export-Formats) for format-specific details.
