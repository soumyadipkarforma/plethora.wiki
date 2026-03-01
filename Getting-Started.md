# 🚀 Getting Started

> Choose your platform and start scraping in under a minute.

---

## Choose Your Platform

| Platform | Best For | Setup Time |
|----------|----------|------------|
| 🌐 [Web App](#web-app) | Quick searches, no installation | Instant |
| 🤖 [AI Chat](#ai-chat-beta) | Conversational research | Instant |
| 💻 [Terminal CLI](#terminal-cli) | Power users, automation, scripting | ~2 min |
| 📦 [Python Library](#python-library) | Developers, integration into projects | ~1 min |

---

## 🌐 Web App

No installation needed. Open your browser and go:

**→ [soumyadipkarforma.github.io/plethora](https://soumyadipkarforma.github.io/plethora/)**

1. Type your search query
2. Choose a detail level (Low / Medium / High)
3. Adjust the number of results (up to 100)
4. Hit **Search**
5. Export results in any format (TXT, MD, JSON, HTML, PDF)

> **Note:** The web app uses [Puter.js](https://puter.com) for CORS-free fetching. On first use, you may be prompted to sign in to Puter (free account).

---

## 🤖 AI Chat (Beta)

Live web-augmented AI chat — ask questions, get answers backed by real-time web data:

**→ [soumyadipkarforma.github.io/plethora/beta/#/chat](https://soumyadipkarforma.github.io/plethora/beta/#/chat)**

1. Type a question in natural language
2. Plethora scrapes the web in real-time
3. AI analyzes the scraped content and responds with citations
4. Choose your AI model: GPT-4o Mini, Claude Sonnet, or Gemini Flash

---

## 💻 Terminal CLI

### Prerequisites

- Python 3.10 or higher
- pip (Python package manager)

### One-Command Setup

**Termux (Android):**
```bash
curl -sL https://raw.githubusercontent.com/soumyadipkarforma/plethora/main/termux-setup | bash
```

**Linux / WSL:**
```bash
curl -sL https://raw.githubusercontent.com/soumyadipkarforma/plethora/main/linux-setup | bash
```

**macOS:**
```bash
curl -sL https://raw.githubusercontent.com/soumyadipkarforma/plethora/main/mac-setup | bash
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/soumyadipkarforma/plethora/main/windows-setup.bat" -OutFile setup.bat; .\setup.bat
```

### Manual Setup

```bash
git clone https://github.com/soumyadipkarforma/plethora.git
cd plethora
pip install -r requirements.txt
```

### Your First Search

```bash
# Quick low-detail search
./scrape-low "artificial intelligence" 5

# Medium detail with 10 results
./scrape-med "climate change" 10

# Deep research with sub-pages
./scrape-high "quantum computing" 10 3
```

### Shell Wrappers

| Command | Level | What It Does |
|---------|-------|-------------|
| `./scrape-low "query" [n]` | Low | Titles + snippets only |
| `./scrape-med "query" [n] [sub]` | Medium | + headings, meta, partial text |
| `./scrape-high "query" [n] [sub]` | High | Full content + sub-page scraping |

### Full CLI

```bash
python src/scrape.py "your query" \
  --level high \
  --results 10 \
  --subpages 3 \
  --format all \
  --workers 8
```

See [CLI Reference](CLI-Reference) for all options.

---

## 📦 Python Library

```bash
pip install plethora
```

```python
from plethora import search, scrape

# Search the web
results = search("machine learning", num_results=10)

# Scrape a specific page
page = scrape("https://example.com")
print(page['title'])
print(page['text'][:500])
```

See [API & Library](API-and-Library) for full documentation.

---

## What's Next?

- **[Report Levels](Report-Levels)** — understand Low / Medium / High
- **[Export Formats](Export-Formats)** — TXT, MD, HTML, JSON, PDF
- **[Configuration](Configuration)** — tune cache, workers, timeouts
- **[Architecture](Architecture)** — how Plethora works under the hood
