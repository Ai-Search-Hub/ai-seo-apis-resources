# Majestic API

> The largest independent backlink index with unique Trust Flow and Citation Flow metrics. Historical data going back to 2006.

| | |
|---|---|
| **Website** | [majestic.com](https://majestic.com) |
| **API Docs** | [developer-support.majestic.com](https://developer-support.majestic.com) |
| **Pricing** | Lite: $49.99/mo, Pro: $99.99/mo, API: $399.99/mo |
| **Free Tier** | Limited free lookups with account |
| **Auth** | API key |
| **Format** | REST API, JSON/XML responses |
| **Rate Limits** | Varies by plan; unit-based consumption |

---

## API Endpoints

### Backlink Data

- Full backlink profiles for any URL or domain
- New and lost backlinks over time
- Link context (surrounding text, link position on page)

### Trust Flow

- Proprietary metric (0–100) measuring quality of links pointing to a URL
- Based on curated seed sites and link distance algorithms

### Citation Flow

- Measures link equity/quantity regardless of quality (0–100)
- Useful in combination with Trust Flow to assess link profile balance

### Topical Trust Flow

- Categorizes backlink profiles by topic relevance
- Shows which topics a domain is most authoritative for
- 800+ topic categories

### Referring Domains

- Unique referring domain analysis
- Domain-level Trust Flow and Citation Flow

### Fresh Index / Historic Index

- **Fresh Index** — Updated frequently with recent crawl data
- **Historic Index** — Full historical data going back to 2006
- Choose based on whether you need recency or depth

---

## AI-Specific Features

None. Majestic remains focused purely on link intelligence.

---

## Code Example

```bash
curl "https://api.majestic.com/api/json?app_api_key=YOUR_KEY&cmd=GetIndexItemInfo&items=1&item0=example.com&datasource=fresh"
```

---

## Strengths

- Largest independent backlink index
- Historical data since 2006 — unmatched for link history research
- Trust Flow / Citation Flow are industry-standard link quality metrics
- Topical Trust Flow adds semantic link categorization
- Dedicated API plan with higher limits

## Limitations

- No keyword data, rank tracking, or site audit features
- No AI visibility or LLM tracking features
- API access requires the highest-tier plan ($399.99/mo)
- Unit-based pricing can be confusing (units ≠ data rows)
- Narrower focus than multi-purpose competitors

---

## Best For

Link-building specialists needing deep link intelligence; digital PR teams assessing link quality; academic SEO researchers; agencies needing historical backlink analysis.

---

[← Back to main list](../../README.md)
