# Moz API

> Trusted authority metrics (Domain Authority, Page Authority, Spam Score) with the most affordable API entry point in the market.

| | |
|---|---|
| **Website** | [moz.com](https://moz.com) |
| **API Docs** | [moz.com/help/links-api](https://moz.com/help/links-api) |
| **Pricing** | $5/mo (750 rows) to $10,000/mo (40M rows) |
| **Free Tier** | Free tier with limited rows |
| **Auth** | API key (Access ID + Secret Key) |
| **Format** | REST API, JSON responses |
| **Rate Limits** | Varies by plan |

---

## API Endpoints

### URL Metrics

- **Domain Authority (DA)** — Predicts how well a domain will rank (0–100 scale)
- **Page Authority (PA)** — Page-level ranking strength prediction
- **Spam Score** — Likelihood a domain is penalized or low-quality
- Linking root domains count
- Total external links

### Link Data

- External links to any URL or domain
- Anchor text distribution analysis
- Followed vs no-follow link breakdown
- Link equity flow analysis

### Top Pages

- Most linked-to pages on any domain
- Sorted by Page Authority or link count

### Anchor Text

- Full anchor text distribution for any domain
- Anchor text diversity metrics

### Brand Authority

- Measures brand search prominence
- Useful for understanding relative brand strength

---

## AI-Specific Features

- AI-powered features announced at MozCon 2024 (specifics evolving)
- Brand Authority metric can indicate AI citation likelihood
- No dedicated AI visibility or LLM tracking endpoints

---

## Code Example

```bash
curl -X POST "https://lsapi.seomoz.com/v2/url_metrics" \
  -H "Content-Type: application/json" \
  -u "ACCESS_ID:SECRET_KEY" \
  -d '{"targets": ["example.com"]}'
```

---

## Strengths

- Most affordable API entry point ($5/mo)
- Industry-standard DA/PA metrics widely used in SEO and digital PR
- Spam Score is uniquely valuable for link quality assessment
- Free tier available for testing
- 20+ years of SEO expertise behind the metrics
- Straightforward setup and documentation

## Limitations

- Smaller backlink index compared to Ahrefs and Majestic
- Data updates periodically (not real-time)
- No keyword research, rank tracking, or site audit endpoints
- No AI visibility or LLM tracking features
- Fewer endpoints overall — focused narrowly on link metrics and authority

---

## Best For

Budget-conscious teams needing reliable authority metrics; agencies doing bulk DA/PA lookups; PR professionals assessing link quality; M&A teams evaluating domain portfolios.

---

[← Back to main list](../../README.md)
