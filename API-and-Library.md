# 📦 API & Library

> Use Plethora as a Python library in your own projects.

---

## Installation

```bash
pip install plethora
```

**Requirements:** Python 3.10+

**Dependencies (installed automatically):**
- `requests` — HTTP client
- `beautifulsoup4` — HTML parsing
- `fpdf2` — PDF generation

**Optional:**
```bash
pip install plethora[rich]  # Adds progress bars
```

---

## Quick Start

```python
from plethora import web_search, scrape_page, scrape_subpages, run, format_report

# Search the web
results = web_search("machine learning", num_results=10)
for r in results:
    print(f"{r['title']} — {r['url']}")

# Scrape a single page
page = scrape_page("https://example.com")
print(page['title'])
print(page['meta_description'])
print(page['text'][:500])

# Deep scrape with sub-pages
page = scrape_page("https://example.com/article")
subpages = scrape_subpages(page, max_subpages=3)
for sp in subpages:
    print(f"  ↳ {sp['title']}")
```

---

## API Reference

### `web_search(query, num_results=10)`

Search DuckDuckGo and return structured results. Supports pagination up to 100 results.

**Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `query` | `str` | — | Search query |
| `num_results` | `int` | `10` | Max results (1–100) |

**Returns:** `list[dict]`
```python
[
    {
        "title": "Page Title",
        "url": "https://example.com",
        "snippet": "Brief description from search results..."
    },
    ...
]
```

---

### `scrape_page(url, use_cache=True, cache_ttl=3600)`

Fetch and parse a single web page.

**Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | `str` | — | Page URL to scrape |
| `use_cache` | `bool` | `True` | Use disk cache |
| `cache_ttl` | `int` | `3600` | Cache TTL in seconds |

**Returns:** `dict`
```python
{
    "url": "https://example.com",
    "title": "Page Title",
    "meta_description": "Description from meta tag",
    "headings": [
        {"level": 1, "text": "Main Heading"},
        {"level": 2, "text": "Sub Heading"},
    ],
    "text": "Full extracted text content...",
    "lists": [
        {"type": "ul", "items": ["Item 1", "Item 2"]},
    ],
    "tables": [
        [["Header 1", "Header 2"], ["Cell 1", "Cell 2"]],
    ],
    "images": [
        {"src": "https://example.com/img.jpg", "alt": "Description"},
    ],
    "links": [
        {"text": "Link Text", "url": "https://example.com/page"},
    ],
}
```

**On error:**
```python
{"url": "https://example.com", "error": "HTTP 403"}
# or
{"url": "https://example.com", "error": "Blocked by robots.txt", "_robots_blocked": True}
```

---

### `scrape_subpages(page_data, max_subpages=3, use_cache=True, cache_ttl=3600)`

Follow internal links from a scraped page and scrape the linked pages.

**Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `page_data` | `dict` | — | Output from `scrape_page()` |
| `max_subpages` | `int` | `3` | Max sub-pages to scrape |
| `use_cache` | `bool` | `True` | Use disk cache |
| `cache_ttl` | `int` | `3600` | Cache TTL in seconds |

**Returns:** `list[dict]` — Same structure as `scrape_page()` output

**Notes:**
- Only follows same-domain links
- Filters out junk URLs (login, signup, media files, anchors)
- Respects robots.txt and rate limiting

---

### `run(query, level, num_results, ...)`

Run the full pipeline: search → scrape → format → save.

**Parameters:**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `query` | `str` | — | Search query |
| `level` | `str` | `"medium"` | `"low"`, `"medium"`, or `"high"` |
| `num_results` | `int` | `5` | Number of results |
| `max_subpages` | `int` | `2` | Sub-pages per result |
| `output_dir` | `str` | `"reports"` | Output directory |
| `workers` | `int` | `4` | Concurrent threads |
| `use_cache` | `bool` | `True` | Enable caching |
| `cache_ttl` | `int` | `3600` | Cache TTL |
| `quiet` | `bool` | `False` | Suppress output |
| `out_format` | `str` | `"txt"` | Format: `txt`, `md`, `html`, `json`, `pdf`, `all` |

**Returns:** `list[str]` — Paths to saved report files

```python
paths = run("AI ethics", level="high", num_results=10, out_format="all")
# ['reports/AI_ethics_high_20260301_153000.txt',
#  'reports/AI_ethics_high_20260301_153000.md', ...]
```

---

### `format_report(data, fmt)`

Format scraped data into a specific output format.

**Parameters:**
| Param | Type | Description |
|-------|------|-------------|
| `data` | `dict` | Report data (query, level, search_results, pages, subpages) |
| `fmt` | `str` | Format: `txt`, `md`, `html`, `json`, `pdf` |

**Returns:** `str` for text formats, `bytes` for PDF

```python
data = {
    "query": "AI",
    "level": "low",
    "search_results": results,
    "pages": [],
    "subpages": {},
}
txt = format_report(data, "txt")
pdf_bytes = format_report(data, "pdf")
```

---

### `clean_text(text)`

Clean extracted text — remove junk characters, Wikipedia markup, control codes.

```python
from plethora.scraper import clean_text

raw = "Hello\u200B world  [edit] [1,2]  {{citation}}  "
clean = clean_text(raw)
# "Hello world"
```

---

## Advanced Usage

### Custom Pipeline

```python
from plethora import web_search, scrape_page, scrape_subpages

# Search
results = web_search("renewable energy", num_results=20)

# Filter results
relevant = [r for r in results if "solar" in r['title'].lower()]

# Scrape with custom processing
for r in relevant:
    page = scrape_page(r['url'], use_cache=False)
    if 'error' not in page:
        print(f"\n{'='*60}")
        print(f"Title: {page['title']}")
        print(f"Headings: {len(page['headings'])}")
        print(f"Text: {page['text'][:200]}...")

        # Get sub-pages
        subs = scrape_subpages(page, max_subpages=2)
        for sp in subs:
            print(f"  ↳ {sp['title']} ({len(sp['text'])} chars)")
```

### Disable Rate Limiting

Not recommended, but if you need raw speed:

```python
import plethora.scraper as s
s.DOMAIN_DELAY = 0  # Remove per-domain delay
```

### Custom User-Agent

```python
import plethora.scraper as s
s.HEADERS["User-Agent"] = "MyBot/1.0"
s.SESSION = s._make_session()  # Rebuild session with new headers
```
