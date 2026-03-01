# ⌨️ CLI Reference

> Complete reference for the Plethora terminal tool.

---

## Synopsis

```bash
python src/scrape.py "QUERY" [OPTIONS]
```

Or use the convenience wrappers:

```bash
./scrape-low  "QUERY" [NUM_RESULTS]
./scrape-med  "QUERY" [NUM_RESULTS] [MAX_SUBPAGES]
./scrape-high "QUERY" [NUM_RESULTS] [MAX_SUBPAGES]
```

---

## Arguments

| Argument | Description |
|----------|-------------|
| `QUERY` | **(Required)** The search query string. Wrap in quotes if it contains spaces. |

---

## Options

| Flag | Long Form | Default | Description |
|------|-----------|---------|-------------|
| `-l` | `--level` | `medium` | Detail level: `low`, `medium`, or `high` |
| `-n` | `--results` | `5` | Number of search results to fetch (1–100) |
| `-s` | `--subpages` | `2` | Max sub-pages to scrape per result (high level only) |
| `-f` | `--format` | `txt` | Output format: `txt`, `md`, `html`, `json`, `pdf`, or `all` |
| `-w` | `--workers` | `4` | Number of concurrent scraping threads |
| `-o` | `--output` | `reports/` | Output directory for generated reports |
| `-q` | `--quiet` | `false` | Suppress progress bars and status output |
| | `--no-cache` | `false` | Disable URL caching (re-fetch everything) |
| | `--cache-ttl` | `3600` | Cache time-to-live in seconds |

---

## Examples

### Basic Searches

```bash
# Quick search — titles and snippets only
python src/scrape.py "machine learning" -l low -n 10

# Standard research — headings, meta, partial content
python src/scrape.py "climate change effects" -l medium -n 15

# Deep research — full content + sub-page scraping
python src/scrape.py "quantum computing applications" -l high -n 10 -s 3
```

### Output Formats

```bash
# Generate all 5 formats at once
python src/scrape.py "renewable energy" -f all

# Markdown report
python src/scrape.py "AI ethics" -f md

# JSON data dump (for further processing)
python src/scrape.py "blockchain" -f json

# PDF report with watermark
python src/scrape.py "space exploration" -f pdf
```

### Performance Tuning

```bash
# Use 8 threads for faster scraping
python src/scrape.py "big data" -w 8

# Quiet mode — no progress bars
python src/scrape.py "cybersecurity" -q

# Fresh data — skip cache
python src/scrape.py "stock market today" --no-cache

# Short cache (5 minutes)
python src/scrape.py "weather forecast" --cache-ttl 300
```

### Shell Wrappers

```bash
# These are equivalent:
./scrape-low "AI" 10
python src/scrape.py "AI" -l low -n 10

./scrape-med "AI" 10 2
python src/scrape.py "AI" -l medium -n 10 -s 2

./scrape-high "AI" 10 3
python src/scrape.py "AI" -l high -n 10 -s 3
```

---

## Output

Reports are saved to the `reports/` directory (or custom path via `-o`):

```
reports/
├── machine_learning_low_20260301_153000.txt
├── climate_change_medium_20260301_153100.md
├── quantum_computing_high_20260301_153200.html
├── renewable_energy_high_20260301_153300.json
└── space_exploration_high_20260301_153400.pdf
```

After generation, the CLI offers to open the first report with `less` (text-based formats).

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success — report(s) generated |
| `1` | Error — invalid arguments, network failure, or no results |

---

## Environment

- **Python:** 3.10+
- **Dependencies:** `requests`, `beautifulsoup4`, `fpdf2`, `rich` (optional, for progress bars)
- **Platforms:** Linux, macOS, Windows, Termux (Android)
