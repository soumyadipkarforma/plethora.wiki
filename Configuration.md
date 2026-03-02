# ⚙️ Configuration

> Tune performance, caching, and behavior.

---

## CLI Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| `--workers` | `8` | 1–32 | Concurrent scraping threads |
| `--cache-ttl` | `3600` | 0–∞ | Cache lifetime in seconds |
| `--no-cache` | `false` | — | Skip URL cache entirely |
| `--results` | `10` | 1–100 | Number of search results |
| `--subpages` | `2` | 0–10 | Sub-pages per result (high only) |
| `--quiet` | `false` | — | Suppress all progress output |

---

## Concurrency

### Workers (CLI)

```bash
# Default: 8 threads
python scrape.py "AI" --level high

# Fast: 16 threads (for powerful machines / fast connections)
python scrape.py "AI" --level high --workers 16

# Gentle: 2 threads (for slow connections / rate-limited sites)
python scrape.py "AI" --level high --workers 2
```

### Batch Size (Web App)

The web app uses a fixed batch size of 6 concurrent fetches. This is hardcoded in `src/scraper.js` and optimized for browser environments.

---

## Caching

### How It Works

The CLI caches scraped page content to disk:
- **Location:** `.cache/` directory (next to the scripts)
- **Format:** JSON files named by URL hash (SHA-256)
- **TTL:** 1 hour by default (3600 seconds)

### Cache Control

```bash
# Use default cache (1 hour)
python scrape.py "AI"

# Fresh data — skip all caching
python scrape.py "AI" --no-cache

# Short cache (5 minutes) — good for news/live data
python scrape.py "AI" --cache-ttl 300

# Long cache (24 hours) — good for stable content
python scrape.py "AI" --cache-ttl 86400
```

### Clear Cache

```bash
rm -rf .cache/
```

> **Note:** The web app does not use disk caching — each search is fresh.

---

## Rate Limiting

### Per-Domain Delay

The CLI enforces a **1-second minimum delay** between requests to the same domain. This is:
- Hardcoded as `DOMAIN_DELAY = 1.0` in `scraper.py`
- Thread-safe (uses `threading.Lock`)
- Per-domain (different domains are not rate-limited against each other)

### robots.txt Compliance

The CLI checks `robots.txt` before scraping any page:
- Cached per-domain (only fetched once)
- If blocked, returns `"Blocked by robots.txt"` error
- If `robots.txt` can't be fetched, defaults to **allow**

> **Note:** The web app does not check `robots.txt` (browser-based scraping).

---

## Timeouts

| Context | Timeout | Configurable? |
|---------|---------|--------------|
| CLI page fetch | 15s | No (hardcoded) |
| CLI search | 15s | No (hardcoded) |
| Web app page fetch | 15s | No (hardcoded) |
| Web app search | 12s | No (hardcoded) |
| Web app abort | Via `AbortController` | No |

---

## User-Agent

Both CLI and web app use a Chrome-like User-Agent string to avoid being blocked:

```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
```

---

## Content Extraction

### Noise Removal

These elements are automatically stripped before content extraction:

```
script, style, nav, footer, header, aside, noscript,
.sidebar, .ad, .advertisement, .promo, .cookie-banner,
.social-share, .share-buttons, .comments, .related-posts,
.infobox, .navbox, .metadata (Wikipedia),
[role='navigation'], [role='banner'], [role='complementary']
```

### Content Targeting

Plethora looks for content in this priority order:
1. `<article>` — blog posts, news articles
2. `<main>` — main content area
3. `.mw-parser-output` — Wikipedia articles
4. `<body>` — fallback

### Text Cleaning Pipeline

All extracted text is cleaned through `clean_text()`:
- Strip control characters
- Remove zero-width Unicode chars
- Remove Wikipedia bracket refs: `[edit]`, `[citation needed]`, `[1,2]`
- Remove template markup: `{{...}}`
- Collapse excessive whitespace and dots
- Remove repeated decorative symbols
