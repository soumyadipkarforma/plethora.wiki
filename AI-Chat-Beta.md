# 🤖 AI Chat (Beta)

> Ask questions in natural language. Get answers backed by real-time web data.

---

## Access

**→ [soumyadipkarforma.github.io/plethora/beta/#/chat](https://soumyadipkarforma.github.io/plethora/beta/#/chat)**

The AI Chat is a **beta feature** that combines Plethora's web scraping engine with large language models to deliver conversational, citation-backed answers.

---

## How It Works

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────┐     ┌──────────────┐
│  Your        │     │  Plethora scrapes │     │  Scraped data │     │  AI generates │
│  Question    │────▶│  the web first    │────▶│  fed as       │────▶│  answer with  │
│              │     │  (DuckDuckGo +    │     │  context to   │     │  citations    │
│              │     │   page content)   │     │  AI model     │     │              │
└─────────────┘     └──────────────────┘     └──────────────┘     └──────────────┘
```

Unlike standard AI chatbots (ChatGPT, Claude, Gemini) which rely on training data with a knowledge cutoff, Plethora AI Chat **scrapes the web in real-time** before every response. This means:

- ✅ **Current events** — "What happened in the news today?"
- ✅ **Live data** — "What's the latest on the Mars mission?"
- ✅ **Recent releases** — "What's new in Python 3.14?"
- ✅ **Breaking news** — "Who won the election?"

---

## Interface

```
┌──────────────────────────────────────────┐
│  🔍 Plethora    🌐 LIVE WEB   [GitHub]  │
├──────────────────────────────────────────┤
│                                          │
│  🤖 Welcome! I search the web in        │
│     real-time to answer your questions.  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ You: Who is the current president  │  │
│  │      of France?                    │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │ 🌐 Searching the web...           │  │
│  │ 📄 Scraping 5 pages...            │  │
│  │                                    │  │
│  │ Based on live web data:            │  │
│  │ Emmanuel Macron is the current     │  │
│  │ president of France, serving since │  │
│  │ May 2017...                        │  │
│  │                                    │  │
│  │ Sources: [1] wikipedia.org         │  │
│  │          [2] france24.com          │  │
│  └────────────────────────────────────┘  │
│                                          │
│  Model: [GPT-4o Mini ▼]                 │
│  ┌──────────────────────────┐ [Send]    │
│  │ Type your question...    │            │
│  └──────────────────────────┘            │
└──────────────────────────────────────────┘
```

---

## AI Models

Choose your preferred AI model from the dropdown:

| Model | Provider | Strengths |
|-------|----------|-----------|
| **GPT-4o Mini** | OpenAI | Fast, great for quick questions |
| **Claude Sonnet** | Anthropic | Detailed, nuanced analysis |
| **Gemini Flash** | Google | Balanced speed and quality |

All models are accessed through **Puter.js** (`puter.ai.chat`) — no API keys needed. Free tier available.

---

## Features

### 🌐 Live Web Scraping

Every message triggers a real-time web search:
1. Your question is converted to a search query
2. DuckDuckGo is searched for relevant pages
3. Top results are scraped for content
4. All scraped content is provided as context to the AI

### 📡 Streaming Responses

Answers stream in token-by-token — you see the response forming in real-time, just like ChatGPT.

### 📝 Markdown Rendering

AI responses support full markdown:
- **Bold**, *italic*, `code`
- Headers, lists, tables
- Code blocks with syntax highlighting
- Links and citations

### 🔍 Status Indicators

Watch the scraping process in real-time:
- `🌐 Searching the web...` — DuckDuckGo query in progress
- `📄 Scraping N pages...` — fetching and extracting content
- `🤖 Thinking...` — AI is generating the response
- `🌐 LIVE WEB` badge — confirms web data is being used

### 💬 Conversation History

The chat maintains conversation context within a session. Follow-up questions work naturally:

```
You: What is quantum computing?
AI:  Quantum computing uses quantum mechanics principles...

You: What companies are working on it?
AI:  Based on current web data, major players include IBM, Google, Microsoft...

You: How does IBM's approach differ from Google's?
AI:  According to recent sources, IBM focuses on superconducting qubits...
```

---

## Tips for Best Results

### ✅ Good Questions

- Specific: *"What were the results of the 2026 French elections?"*
- Current: *"What is the latest iPhone model?"*
- Factual: *"What is the population of Tokyo in 2026?"*
- Comparative: *"How does React compare to Vue.js in 2026?"*

### ⚠️ Less Effective Questions

- Very broad: *"Tell me about science"* (too wide, web results scatter)
- Personal: *"What should I have for dinner?"* (not a web search question)
- Mathematical: *"What is 247 × 183?"* (AI can compute, web scraping adds nothing)

### 💡 Pro Tips

1. **Be specific** — the more specific your question, the better the web search targets relevant pages
2. **Ask follow-ups** — the AI remembers conversation context
3. **Try different models** — Claude tends to give more detailed answers, GPT-4o Mini is faster
4. **Check the status** — if you see "Scraping 0 pages", try rephrasing your question

---

## Technical Details

### System Prompt

The AI receives a structured system prompt:

```
You are Plethora AI — a web-augmented assistant.
Today's date: {current_date}

LIVE WEB DATA (scraped moments ago):
{scraped_content}

Rules:
- Base answers on the provided web data
- Cite sources when possible
- If data is insufficient, say so honestly
- Include relevant URLs from the scraped results
```

### Web Search Pipeline

```javascript
async function webSearch(query) {
  // 1. Search DuckDuckGo (up to 10 results)
  const results = await searchDuckDuckGo(query, 10)
  
  // 2. Scrape top result pages (batch of 6 concurrent)
  const pages = await scrapePagesBatch(
    results.map(r => r.url),
    1500  // max chars per page
  )
  
  // 3. Format as context string
  return {
    context: formatContext(results, pages),
    resultCount: results.length,
    scrapedPages: pages.filter(p => p).length
  }
}
```

### Streaming

Responses use `puter.ai.chat()` with `stream: true`:

```javascript
const stream = await puter.ai.chat(model, messages, { stream: true })
for await (const chunk of stream) {
  if (chunk?.text) {
    appendToResponse(chunk.text)
  }
}
```

---

## Known Limitations

- **Beta feature** — occasional instability expected
- **Puter.js dependency** — requires Puter.js CDN availability
- **Free tier limits** — Puter.js free tier has usage caps on AI models
- **Scraping failures** — some sites block automated requests; the AI notes when data is limited
- **No image analysis** — AI receives text content only, not images
- **Session-only memory** — conversation history resets on page refresh
