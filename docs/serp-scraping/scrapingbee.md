# ScrapingBee

> High-performance SERP scraping API with real browser rendering, proxy rotation, and clean JSON output.

| | |
|---|---|
| **Website** | [scrapingbee.com](https://www.scrapingbee.com) |
| **API Docs** | [scrapingbee.com/documentation](https://www.scrapingbee.com/documentation/) |
| **Pricing** | Volume-based plans. Pay-as-you-go and premium options available. |
| **Free Tier** | Free trial credits available |
| **Auth** | API key |
| **Format** | REST API, JSON responses |

---

## Key Features

### Organic Results API

- Clean JSON output of Google organic results
- Structured data: title, URL, snippet, position, SERP features
- Historical and real-time results

### Local Results API

- Location-based rank tracking
- Geo-targeted search results for local SEO monitoring

### Real Browser Rendering

- Full JavaScript execution for dynamic SERPs
- Handles modern SPAs and JS-heavy pages
- Captures complete page content

### Proxy Rotation

- Automatic IP rotation to avoid blocks
- Residential and datacenter proxy pools
- Global proxy coverage

### Device & Location Targeting

- Desktop and mobile SERP results
- Country and city-level geo-targeting
- Language-specific results

---

## Code Example

```python
import requests

response = requests.get(
    "https://app.scrapingbee.com/api/v1/store/google",
    params={
        "api_key": "YOUR_API_KEY",
        "search": "best seo apis 2025",
        "language": "en",
        "country_code": "us"
    }
)

results = response.json()
for result in results.get("organic_results", []):
    print(result["title"], result["url"], result["position"])
```

---

## Strengths

- Clean, structured JSON output
- Real browser rendering handles JavaScript-heavy pages
- Automatic proxy rotation eliminates blocking issues
- Scalable for large-scale SERP collection
- Good documentation and SDKs

## Limitations

- Primarily a scraping tool — no keyword metrics, backlink data, or domain authority
- Costs scale with volume
- Dependent on Google's page structure (can break with changes)
- No AI engine scraping (use Cloro or DataForSEO for LLM data)

---

## Best For

Developers building custom rank trackers or SERP analysis tools; teams needing raw SERP data without managing scraping infrastructure.

---

[← Back to main list](../../README.md)
