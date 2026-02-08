# Cloro

> The scraper for SEO and AI SEO. Get real user-interface responses from ChatGPT, Perplexity, Gemini, Copilot, Grok, AI Mode, AI Overview, and Google Search — structured as JSON, at any scale.

| | |
|---|---|
| **Website** | [cloro.dev](https://cloro.dev) |
| **API Docs** | [docs.cloro.dev](https://docs.cloro.dev) |
| **Pricing** | Credit-based. Hobby: $100/mo. Growth: $500/mo. Enterprise: custom. |
| **Free Tier** | 500 free credits on signup (no credit card required) |
| **Format** | REST API, JSON responses |
| **Rate Limits** | Concurrent job limits: 10 (Hobby) → 100 (Business). Enterprise: custom. |
| **Uptime** | 99.99% ([status.cloro.dev](https://status.cloro.dev)) |
| **Scale** | 200M+ monthly API calls |

---

## Why Cloro Over Direct LLM APIs

The core value proposition: direct LLM API responses are **not the same** as what users see in the UI. Cloro scrapes the actual user interface, which means:

- You get **real sources and citations** (LLM APIs don't return these)
- Responses match what users actually see, not API-only outputs
- Up to 12x cost savings vs direct LLM API calls
- Single integration point for multiple AI engines instead of managing each separately

---

## Supported Models & Credit Costs

| Model | Credits per Request |
|-------|-------------------|
| ChatGPT (query fan-out) | 7 |
| ChatGPT (web search) | 5 |
| ChatGPT (basic) | 3 |
| Perplexity | 3 |
| Grok | 3 |
| Copilot | 3 |
| AI Mode | 4 |
| AI Overview (incl. SERP) | 5 |
| Gemini | 4 |
| Google Search (n=10) | 3 |
| Google Search (n=30) | 4 |
| Google Search (n=100) | 5 |
| Meta AI | Coming soon |

---

## Response Structure

Every response returns structured, parsed data:

```json
{
  "success": true,
  "result": {
    "text": "Plain text response",
    "sources": [
      {
        "position": 1,
        "url": "https://example.com/page",
        "label": "Source Title",
        "description": "Source description"
      }
    ],
    "html": "<div>...</div>",
    "markdown": "**Formatted** response...",
    "searchQueries": ["related query 1", "related query 2"],
    "shoppingCards": [...],
    "entities": [...]
  }
}
```

Key parsed objects per model:
- **Sources / Citations** — URLs, labels, descriptions, positions
- **Search Queries** — Fan-out queries the model executed
- **Shopping Cards** — Product data (name, brand, price, rating, reviews)
- **Entities** — Named entities extracted from responses
- **HTML / Markdown / Text** — Multiple format options

---

## Code Examples

### Python

```python
import requests

response = requests.post(
    "https://api.cloro.dev/v1/monitor/chatgpt",
    headers={
        "Authorization": "Bearer sk_live_your_api_key_here",
        "Content-Type": "application/json"
    },
    json={
        "prompt": "What are the best project management tools?",
        "country": "US",
        "include": {
            "markdown": True
        }
    }
)

data = response.json()
print(data["result"]["sources"])  # Get cited sources
```

### JavaScript

```javascript
const response = await fetch('https://api.cloro.dev/v1/monitor/chatgpt', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer sk_live_your_api_key_here',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    prompt: "What are the best project management tools?",
    country: "US",
    include: { markdown: true }
  })
});

const data = await response.json();
console.log(data.result.sources);
```

### cURL

```bash
curl -X POST https://api.cloro.dev/v1/monitor/chatgpt \
  -H "Authorization: Bearer sk_live_your_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "What are the best project management tools?",
    "country": "US",
    "include": { "markdown": true }
  }'
```

---

## Pricing Plans

| Plan | Monthly | Credits | Per 1K Credits | Concurrency |
|------|---------|---------|----------------|-------------|
| Hobby | $100 | 250,000 | $0.40 | 10 jobs |
| Starter | $250 | 694,444 | $0.36 | 25 jobs |
| Growth | $500 | 1,562,500 | $0.32 | 50 jobs |
| Business | $1,000 | 3,333,333 | $0.30 | 100 jobs |
| Enterprise | Custom | Custom | Discounted | Custom |

Overages allowed — extra credits billed in the following invoice. Credits do not roll over.

---

## Strengths

- Real UI scraping (not API-based) — gets actual user-facing responses with sources
- Broadest model coverage: ChatGPT, Perplexity, Gemini, Copilot, Grok, AI Mode, AI Overview, Google Search
- Structured parsed output (sources, entities, shopping cards, markdown)
- Geographic targeting (country-level)
- Simple, clean REST API with excellent documentation
- 500 free credits to start, no credit card
- 99.99% uptime, 200M+ monthly API calls handled

## Limitations

- Scraping-based — response times can be 10-25 seconds depending on the model
- Credit costs vary by model and mode (fan-out is more expensive)
- No built-in analytics dashboard — it's a data API, not a monitoring platform
- Credits don't roll over between months
- Meta AI support not yet live

---

## Best For

AI SEO tool builders who need raw, structured LLM response data; brands monitoring how AI platforms cite their content; developers building AI visibility tracking products; anyone who needs the actual UI response (with sources) rather than API-only outputs.

---

[← Back to main list](../../README.md)
