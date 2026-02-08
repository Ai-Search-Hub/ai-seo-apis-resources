# Semrush API

> Comprehensive digital marketing platform API spanning SEO, PPC, content marketing, and competitive intelligence.

| | |
|---|---|
| **Website** | [semrush.com](https://www.semrush.com) |
| **API Docs** | [developer.semrush.com](https://developer.semrush.com) |
| **Pricing** | Business plan (~$499.95/mo) + separate API unit purchases ($20–$250 per 1M units) |
| **Free Tier** | 14-day free trial on Semrush One plans |
| **Auth** | API key |
| **Format** | REST API, CSV/JSON responses |
| **Rate Limits** | 10 requests/second |

---

## API Endpoints

### Domain Analytics

- Organic search positions, paid search data
- Traffic estimates, competitor identification
- Domain vs domain comparison
- Domain overview with historical trends

### Keyword Analytics

- Search volume, keyword difficulty, CPC, SERP features
- Keyword variations, related keywords, question-based terms
- Broad match, phrase match, exact match suggestions
- 26B+ keyword database

### Backlinks

- Referring domains, anchor text distribution, backlink types
- New and lost backlinks tracking
- **Note:** 40 API units per line of backlink data

### Site Audit

- 140+ on-page and technical SEO issue detection
- Core Web Vitals, HTTPS security, crawlability
- Internal linking analysis, markup validation

### Position Tracking

- Daily rank monitoring by keyword, location, device
- Position distribution segmentation
- SERP feature tracking

### Content Marketing

- Topic research, SEO content templates
- Writing assistant integration
- Content audit and optimization scoring

---

## AI-Specific Features

- **AI Toolkit** — Brand performance reports, sentiment analysis, competitive perception metrics in AI-generated answers
- **Semrush Copilot** — Built-in AI assistant for SEO task automation
- Tracks visibility in **Google AI Overviews, Google AI Mode, and ChatGPT**
- Weekly data updates for AI visibility metrics
- 2,500+ app integrations via Pipedream
- SEO AI Agent (public beta, launched Feb 2025)

---

## Code Example

```bash
# Domain organic search keywords
curl "https://api.semrush.com/?type=domain_organic&key=YOUR_API_KEY&display_limit=10&domain=example.com&database=us"
```

---

## Strengths

- Broadest digital marketing coverage (SEO + PPC + content + social)
- 26B+ keyword database with strong filtering options
- 140+ technical audit checks
- AI Toolkit integrates AI visibility with traditional SEO
- 60+ third-party apps in marketplace
- Strong competitive intelligence for both organic and paid search

## Limitations

- API units can become costly at scale (separate purchase from subscription)
- 10 requests/second rate limit
- AI Toolkit charged separately unless on high-tier Semrush One plans
- Complex pricing structure with multiple layers
- Beginners may find the platform overwhelming

---

## Best For

Full-stack marketing teams and agencies needing a unified SEO + PPC + content platform; businesses already invested in the Semrush ecosystem.

---

[← Back to main list](../../README.md)
