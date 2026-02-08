# Ahrefs API

> Industry-leading backlink index (35T+ links) with powerful keyword, SERP, and content explorer data via API v3.

| | |
|---|---|
| **Website** | [ahrefs.com](https://ahrefs.com) |
| **API Docs** | [docs.ahrefs.com](https://docs.ahrefs.com) |
| **Pricing** | Enterprise plan ($14,990/yr) + $500 add-on for 500K API rows |
| **Free Tier** | None for API access |
| **Auth** | Bearer token |
| **Format** | REST API, JSON responses |
| **Rate Limits** | Unit-based; min ~50 units per request, varies by endpoint |

---

## API Endpoints

### Site Explorer

- **Overview** — Domain Rating, organic traffic, referring domains, backlink counts
- **Backlinks** — Full backlink profiles with anchor text, link type, referring domain authority
- **Referring Domains** — Unique domains linking to a target
- **Organic Keywords** — Keywords a domain ranks for with positions, volume, traffic
- **Top Pages** — Most linked-to and most trafficked pages
- **Outgoing Links** — External links from a target

### Keywords Explorer

- Keyword metrics across **9 search engines** (Google, YouTube, Bing, Amazon, etc.)
- Search volume, keyword difficulty, CPC, clicks data
- **Traffic Potential** — Estimated traffic the top-ranking page receives (unique to Ahrefs)
- Related keywords, questions, also rank for

### SERP Overview

- Top 100 search results for any keyword
- Per-result metrics: DR, backlinks, traffic, keywords

### Batch Analysis

- Bulk URL and domain metric retrieval
- Efficient for processing large lists

---

## AI-Specific Features

- **Brand Radar** — Tracks brand visibility across AI platforms (ChatGPT, Perplexity, Google AI Overviews). Available as a paid add-on.
- **AI Content Helper** — Scores content against top-ranking pages for relevance
- AI-powered keyword suggestions in 40+ languages
- **AI Visibility** and **AI PR** — Add-on modules for monitoring AI search presence

---

## Code Example

```bash
curl -X GET "https://api.ahrefs.com/v3/site-explorer/overview?target=example.com&mode=domain" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Accept: application/json"
```

---

## Strengths

- Largest backlink index (35T+ links) with fast discovery of new links
- "Traffic Potential" metric gives realistic keyword value estimates
- Content Explorer scans 14B+ pages for topic research
- Strong data accuracy for organic keyword and backlink data
- Multi-search engine keyword data (9 engines)

## Limitations

- API access restricted to Enterprise plan only (~$14,990/yr minimum)
- Credit-based system can escalate costs for power users
- No free trial or refund policy
- AI features (Brand Radar, AI PR) cost extra as add-ons
- Limited PPC and social media data compared to Semrush

---

## Best For

SEO specialists and link builders needing the deepest backlink data; enterprises with budget for premium API access; teams building backlink-centric analysis tools.

---

[← Back to main list](../../README.md)
