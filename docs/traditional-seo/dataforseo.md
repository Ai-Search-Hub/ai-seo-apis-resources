# DataForSEO

> The most modular, pay-as-you-go SEO API platform. 50+ APIs covering every facet of SEO, PPC, and AI optimization data.

| | |
|---|---|
| **Website** | [dataforseo.com](https://dataforseo.com) |
| **API Docs** | [docs.dataforseo.com](https://docs.dataforseo.com) |
| **Pricing** | Pay-as-you-go, $50 minimum top-up (no monthly fee) |
| **Free Tier** | $1 free credit on signup + unlimited sandbox testing |
| **Auth** | HTTP Basic Auth (login + password) |
| **Format** | REST API, JSON responses |
| **Rate Limits** | Up to 2,000 req/min (most APIs); 30 concurrent for Backlinks & Labs |

---

## API Endpoints

### SERP API

Real-time SERP data from Google, Bing, Yahoo, Baidu, DuckDuckGo, Yandex, Naver, YouTube, and more.

- **Google Organic** — Full organic results with SERP features
- **Google AI Overview / AI Mode** — AI-generated results from Google search
- **Google Maps, News, Images, Jobs, Shopping** — Vertical search results
- **AI Summary** — Generates SERP overview based on prompts ($0.01/task)
- **SERP Screenshot** — High-quality SERP image capture ($0.004/image)
- Supports Standard Queue ($0.0006), Priority Queue ($0.0012), and Live Mode ($0.002) per task

### Keywords Data API

- Search volume, CPC, competition level, keyword suggestions
- Data sourced from Google Ads, Bing, and other providers
- Keyword suggestions by seed keyword, URL, or category

### Backlinks API

- **Index size:** 562B+ external backlinks
- Referring domains, anchor text, link types, new/lost backlinks
- Backlink history, domain/page intersection
- **Pricing:** $100/mo subscription + $0.02/request + $0.00003/row

### DataForSEO Labs API

- Advanced keyword research: keyword gap analysis, domain intersection
- Competitor analysis, ranking distribution
- Categories and topics mapping

### OnPage API

- Full website crawling and technical SEO audit
- Checks: broken links, redirects, meta tags, duplicate content, page speed
- Custom crawl parameters and depth settings

### Domain Analytics API

- Traffic estimates, technology stack detection
- Domain WHOIS data, hosting info
- Competitor domain comparisons

### AI Optimization API

- **LLM Scraper** — Scrape ChatGPT search results
- **LLM Responses API** — Analyze how LLMs respond to queries about your brand
- **LLM Mentions** — Track brand mentions across LLM outputs
- **AI Search Volume** — Estimated keyword usage in AI tools

### Other APIs

- **Content Analysis API** — Sentiment analysis, content trends, topic research
- **Business Data API** — Google Business Profile, Trustpilot, Tripadvisor reviews
- **Merchant API** — Google Shopping, Amazon product data
- **Social Media API** — Social signals and engagement data
- **App Data API** — App store rankings and data
- **Content Generation API** — AI-powered content creation

---

## Code Example

```python
import requests
import json

# Basic Auth
login = "your_login"
password = "your_password"

# Google Organic SERP (Live)
url = "https://api.dataforseo.com/v3/serp/google/organic/live/advanced"
payload = json.dumps([{
    "keyword": "best project management tools",
    "location_code": 2840,
    "language_code": "en",
    "device": "desktop"
}])

response = requests.post(url, data=payload, auth=(login, password),
                         headers={"Content-Type": "application/json"})
print(response.json())
```

---

## Strengths

- Most granular pricing — pay only for what you use
- Broadest API coverage (50+ APIs) of any SEO data provider
- AI Optimization APIs for LLM brand monitoring
- No monthly subscription required (except Backlinks)
- Unlimited sandbox for testing
- Transparent backlink scoring algorithm (documented methodology)
- 99.95% uptime, 24/7 support

## Limitations

- API-only — no GUI dashboard for data exploration
- Backlinks API requires separate $100/mo subscription
- Extensive endpoint options require technical expertise to navigate
- Can become expensive at very high volumes

---

## Best For

Developers building custom SEO tools, agencies needing flexible data at scale, SaaS companies integrating SEO data into products.

---

[← Back to main list](../../README.md)
