# Google Search Console API

> The definitive free source of your website's Google search performance data, straight from Google.

| | |
|---|---|
| **Website** | [search.google.com/search-console](https://search.google.com/search-console) |
| **API Docs** | [developers.google.com/webmaster-tools](https://developers.google.com/webmaster-tools/v1/api_reference_index) |
| **Pricing** | Free |
| **Auth** | OAuth 2.0 |
| **Format** | REST API, JSON responses |
| **Rate Limits** | Generous for most use cases |

---

## API Endpoints

### Search Analytics

- **Queries** — Keywords your site appears for in Google search
- **Clicks** — Number of clicks from search results
- **Impressions** — Number of times your site appeared in results
- **CTR** — Click-through rate per query
- **Average Position** — Mean ranking position per query
- Filterable by: country, device, page, date range, search type (web, image, video, news)
- Hourly data exports available (introduced January 2025)

### Index Coverage

- Which pages are indexed by Google
- Errors, warnings, excluded pages with reasons
- Valid pages with and without issues

### Sitemaps

- Submission and monitoring status
- Errors and warnings per sitemap

### URL Inspection

- Crawl, index, and serving information for specific URLs
- Mobile usability status
- Rich result eligibility
- AMP status

### Core Web Vitals

- LCP (Largest Contentful Paint)
- FID / INP (First Input Delay / Interaction to Next Paint)
- CLS (Cumulative Layout Shift)
- Desktop and mobile breakdowns

### Links Report

- External links pointing to your site
- Internal links between your pages
- Top linking sites and anchor text

---

## Code Example

```python
from google.oauth2 import service_account
from googleapiclient.discovery import build

credentials = service_account.Credentials.from_service_account_file(
    'service-account.json',
    scopes=['https://www.googleapis.com/auth/webmasters.readonly']
)

service = build('searchconsole', 'v1', credentials=credentials)

response = service.searchanalytics().query(
    siteUrl='https://example.com',
    body={
        'startDate': '2026-01-01',
        'endDate': '2026-02-01',
        'dimensions': ['query'],
        'rowLimit': 25
    }
).execute()

for row in response.get('rows', []):
    print(row['keys'][0], row['clicks'], row['impressions'], row['position'])
```

---

## Strengths

- Free, first-party data direct from Google
- Most authoritative source for how Google sees your site
- Hourly data exports for near-real-time monitoring
- Index coverage and URL inspection are unique to this API
- Core Web Vitals data tied to actual ranking signals

## Limitations

- ~2-day data delay for Search Analytics
- Only 16 months of historical data available
- 46% of clicks from anonymous/hidden query terms
- No competitor data
- No keyword difficulty, backlink, or CPC metrics
- Only covers Google — no Bing, YouTube, or AI engine data

---

## Best For

Every SEO professional — this is foundational data. Use alongside paid APIs for competitive context.

---

[← Back to main list](../../README.md)
