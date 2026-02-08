# Google PageSpeed Insights API

> Free API for measuring page performance, accessibility, and SEO quality powered by Lighthouse.

| | |
|---|---|
| **Website** | [pagespeed.web.dev](https://pagespeed.web.dev) |
| **API Docs** | [developers.google.com/speed/docs/insights](https://developers.google.com/speed/docs/insights/v5/get-started) |
| **Pricing** | Free |
| **Auth** | API key (recommended, not required for light usage) |
| **Format** | REST API, JSON responses |
| **Rate Limits** | ~25,000 requests/day with API key |
| **Endpoint** | `https://www.googleapis.com/pagespeedonline/v5/runPagespeed` |

---

## Data Returned

### Performance Score (0–100)

Composite score based on weighted Core Web Vitals and Lighthouse metrics.

### Core Web Vitals

- **LCP** (Largest Contentful Paint) — Loading performance
- **FID / INP** (First Input Delay / Interaction to Next Paint) — Interactivity
- **CLS** (Cumulative Layout Shift) — Visual stability
- **FCP** (First Contentful Paint) — Initial render speed
- **TTFB** (Time to First Byte) — Server response time

### Lab Data (Lighthouse)

Simulated performance metrics under controlled conditions. Useful for debugging.

### Field Data (CrUX)

Real-user metrics from the Chrome User Experience Report. Reflects actual visitor experience. **Note:** Google plans to discontinue CrUX data from this API.

### Additional Scores

- **Accessibility Score** (0–100) — Automated accessibility audit
- **SEO Score** (0–100) — Basic SEO best practices check
- **Best Practices Score** (0–100) — Security, modern web standards

### Optimization Suggestions

Actionable recommendations for each metric (e.g., image optimization, unused JavaScript, render-blocking resources).

---

## Code Example

```javascript
const API_KEY = "YOUR_API_KEY";
const URL = "https://example.com";
const endpoint = `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=${URL}&key=${API_KEY}&strategy=mobile`;

const response = await fetch(endpoint);
const data = await response.json();

const perf = data.lighthouseResult.categories.performance.score * 100;
const lcp = data.lighthouseResult.audits["largest-contentful-paint"].displayValue;
const cls = data.lighthouseResult.audits["cumulative-layout-shift"].displayValue;

console.log(`Performance: ${perf}, LCP: ${lcp}, CLS: ${cls}`);
```

---

## Strengths

- Free with generous rate limits
- Core Web Vitals are actual Google ranking signals
- Both lab and field data in one response
- Desktop and mobile analysis
- Integrates easily into CI/CD pipelines
- Optimization suggestions are actionable

## Limitations

- Lab data may not reflect real-world conditions
- CrUX field data being discontinued from this API
- One URL at a time (no bulk analysis natively)
- Rate limits can be restrictive for large-scale site crawling
- No historical data — snapshot only

---

## Best For

Automated performance monitoring in CI/CD; bulk page speed audits; tracking Core Web Vitals as a ranking factor.

---

[← Back to main list](../../README.md)
