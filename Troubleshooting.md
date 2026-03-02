# 🔧 Troubleshooting

> Common issues and how to fix them.

---

## Web App Issues

### "No results found" or empty search

**Cause:** Puter.js session expired or not loaded.

**Fix:**
1. Refresh the page
2. If prompted, sign in to Puter (free account)
3. Check your internet connection
4. Try a different search query

---

### Pages timing out / "Scraping failed"

**Cause:** Some sites block automated requests or are slow to respond.

**Fix:**
- This is expected for some sites — Plethora skips timed-out pages and returns the rest
- Try reducing the number of results
- Use **Low** level for faster results (no page visits)

---

### AI Chat says "Unable to find information"

**Cause:** The web scraping step returned no useful content.

**Fix:**
1. Try rephrasing your question with more specific keywords
2. Check that Puter.js is loaded (look for the 🌐 LIVE WEB badge)
3. Try a different AI model from the dropdown
4. The question might be too niche for web results — try broader terms

---

### PDF export not working

**Cause:** jsPDF library failed to generate.

**Fix:**
- Try with fewer results (large PDFs can fail in the browser)
- Use the **TXT** or **MD** export as an alternative
- Check browser console for errors

---

## CLI Issues

### `ModuleNotFoundError: No module named 'requests'`

**Fix:**
```bash
pip install requests beautifulsoup4 fpdf2
# or
pip install -r requirements.txt
```

---

### `Permission denied: ./scrape-low`

**Fix:**
```bash
chmod +x scrape-low scrape-med scrape-high common
```

---

### DuckDuckGo returning no results

**Cause:** DuckDuckGo may temporarily rate-limit or block requests.

**Fix:**
1. Wait a minute and try again
2. Use `--no-cache` to ensure fresh requests
3. Check if DuckDuckGo works in your browser
4. Try a VPN if your IP is blocked

---

### Cache issues / stale data

**Fix:**
```bash
# Skip cache for this search
python scrape.py "query" --no-cache

# Clear all cached data
rm -rf .cache/
```

---

### `robots.txt` blocking too many sites

**Cause:** Plethora respects `robots.txt` by default, which blocks scraping on some sites.

**Note:** This is by design — Plethora is a polite scraper. The blocked sites will show as errors in the report, but other sites will still be scraped.

---

### PDF generation fails with encoding errors

**Cause:** `fpdf2` only supports latin-1 characters. Non-latin characters (Chinese, Arabic, emoji) are replaced with `?`.

**Fix:**
- This is a known limitation of the PDF format in the CLI
- Use **HTML** or **JSON** format for full Unicode support
- The web app's PDF (jsPDF) handles Unicode better

---

### Rich progress bars not showing

**Cause:** The `rich` library is optional.

**Fix:**
```bash
pip install rich
```

Without `rich`, plain text progress output is used instead.

---

## PyPI Package Issues

### `plethora` command not found after `pip install`

**Fix:**
```bash
# Make sure pip scripts are in PATH
python -m plethora.cli "test query"

# Or check where pip installs scripts
pip show plethora | grep Location
```

---

### Import errors

```python
# Correct import
from plethora import web_search, scrape_page, run

# NOT from plethora.plethora import ...
```

---

## General Issues

### Slow scraping

**Tips:**
- Increase workers: `--workers 16`
- Use **Low** level for speed
- Reduce result count
- Rate limiting adds ~1s per domain — this is intentional

### High memory usage with 100 results on High level

**Cause:** Each page stores full text, headings, links, images, lists, tables, plus sub-pages.

**Fix:**
- Use **Medium** level for large result counts
- Reduce `--subpages` to 1 or 0
- Use `--format json` and process incrementally

---

## Still Stuck?

- 🐛 [Open an issue](https://github.com/soumyadipkarforma/plethora/issues)
- 📧 Email: soumyadipkarforma@gmail.com
- 🐦 X/Twitter: [@soumyadip_k](https://x.com/soumyadip_k)
