# Google Custom Search JSON API

> Programmatic access to Google search results for custom search engines in structured JSON format.

| | |
|---|---|
| **Website** | [programmablesearchengine.google.com](https://programmablesearchengine.google.com) |
| **API Docs** | [developers.google.com/custom-search/v1/overview](https://developers.google.com/custom-search/v1/overview) |
| **Pricing** | Free: 100 queries/day. Paid: $5 per 1,000 queries (up to 10K/day). |
| **Auth** | API key + Custom Search Engine ID |
| **Format** | REST API, JSON responses |
| **Rate Limits** | 100/day (free); 10,000/day (paid) |

---

## Data Returned

- **Title, URL, Snippet** — For each search result
- **Metadata** — Page-level info, date, language
- **Image search** — Dedicated image result support
- **Filtering** — By date, site, language, country, file type
- **Total results count** — Estimated result count for the query

---

## Code Example

```bash
curl "https://www.googleapis.com/customsearch/v1?key=YOUR_KEY&cx=YOUR_CX_ID&q=best+seo+tools"
```

---

## Strengths

- Official Google API — no scraping risks
- Structured JSON output
- Simple to integrate
- Free tier available

## Limitations

- Not a full SERP API — no ads, featured snippets, People Also Ask, or rich results
- Limited to your configured custom search engine scope
- Low free tier (100 queries/day)
- Maximum 10,000 queries/day even on paid plan
- 10 results per request maximum

---

## Best For

Simple, low-volume Google search result retrieval; prototyping search-based features; situations where compliance with Google's ToS is critical.

---

[← Back to main list](../../README.md)
