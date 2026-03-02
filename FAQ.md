# ❓ FAQ

> Frequently asked questions about Plethora.

---

### What is Plethora?
Plethora is a multi-platform web scraping and research tool. It searches the web via DuckDuckGo, scrapes page content, and generates structured reports at three detail levels (Low/Medium/High) in five formats (TXT/MD/HTML/JSON/PDF).

### Is Plethora free?
Yes, completely free and open source under the MIT license.

### Does Plethora use Google?
No. Plethora uses DuckDuckGo's HTML search endpoint — no API keys, no tracking, no rate limits.

### How many results can I get?
Up to 100 results per search. DuckDuckGo pagination fetches ~20 results per page, up to 5 pages concurrently.

### Does Plethora track me?
No. The CLI runs entirely on your machine. The web app runs in your browser — no data is sent to any server except the pages you're scraping.

### What is Puter.js?
[Puter.js](https://puter.com) is a JavaScript SDK that provides CORS-free fetching and AI model access. The web app uses it to bypass browser CORS restrictions when scraping pages. Free tier available.

### Can I use Plethora in my own Python project?
Yes! Install via `pip install plethora` and import functions like `web_search()`, `scrape_page()`, and `run()`. See the [API & Library](API-and-Library) page.

### What AI models does the beta chat support?
GPT-4o Mini (OpenAI), Claude Sonnet (Anthropic), and Gemini Flash (Google) — all via Puter.js.

### Does the AI chat have real-time data?
Yes! Unlike standard AI chatbots, Plethora AI Chat scrapes the web in real-time before every response, so it can answer questions about current events.

### What Python version do I need?
Python 3.10 or higher.

### Can I scrape any website?
The CLI respects `robots.txt` — if a site blocks scraping, Plethora will skip it. The web app doesn't check `robots.txt` but some sites may block or timeout.

### How do I report a bug?
[Open an issue on GitHub](https://github.com/soumyadipkarforma/plethora/issues) or email soumyadipkarforma@gmail.com.

### Who made Plethora?
Soumyadip Karforma. Find me on [GitHub](https://github.com/soumyadipkarforma), [Instagram](https://instagram.com/soumyadip_karforma), [X](https://x.com/soumyadip_k), or [YouTube](https://youtube.com/@soumyadip_karforma).
