# 🔍 Awesome AI SEO APIs for Generative search engine optimization, GEO and AI search

> A curated list of APIs for SEO and AI SEO metrics — from traditional rank tracking and backlink analysis to next-gen AI visibility and Generative Engine Optimization (GEO).

[![Last Updated](https://img.shields.io/badge/Last%20Updated-February%202026-blue)]()
[![APIs Listed](https://img.shields.io/badge/APIs%20Listed-16-green)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Why This Repo Exists

The SEO data landscape is fragmenting fast. Traditional metrics (keywords, backlinks, domain authority) now live alongside a new category: **AI Visibility** — tracking how brands appear in AI-generated answers from ChatGPT, Perplexity, Google AI Overviews, and others. This repo collects every API that matters, with honest analysis of what each one actually provides.

**Rules for inclusion:** The tool must have a **publicly accessible API** (REST, GraphQL, or programmatic data access). Dashboard-only tools without API endpoints are excluded.

---

## 📑 Table of Contents

- [Traditional SEO Data APIs](#-traditional-seo-data-apis)
- [AI Visibility & GEO APIs](#-ai-seo--geo-apis)
- [Google Free APIs](#-google-free-apis)
- [SERP Scraping & Data APIs](#-serp-scraping--data-apis)
- [Comparison Tables](#-comparison-tables)
- [Decision Framework](#-decision-framework)
- [Contributing](#contributing)
- [License](#license)

---

## 🏗 Traditional SEO Data APIs

APIs for keyword research, backlink analysis, rank tracking, domain metrics, and site audits.

| API | Specialty | Pricing Model | Entry Price | Docs Page |
|-----|-----------|---------------|-------------|-----------|
| **DataForSEO** | 50+ modular APIs covering all SEO data | Pay-as-you-go | $50 min top-up | [→ docs](docs/traditional-seo/dataforseo.md) |
| **Ahrefs** | Industry-leading backlink index (35T+ links) | Subscription + units | ~$14,990/yr (Enterprise) | [→ docs](docs/traditional-seo/ahrefs.md) |
| **Semrush** | Full-stack SEO + PPC + content platform | Subscription + API units | ~$499.95/mo (Business) | [→ docs](docs/traditional-seo/semrush.md) |
| **Moz** | Domain Authority, Page Authority, Spam Score | Row-based | $5/mo (750 rows) | [→ docs](docs/traditional-seo/moz.md) |
| **Majestic** | Deepest historical backlink data (since 2006) | Subscription | $49.99/mo (Lite) | [→ docs](docs/traditional-seo/majestic.md) |
| **Serpstat** | All-in-one SEO data with 7B+ keyword DB | Credit-based | Varies | [→ docs](docs/traditional-seo/serpstat.md) |
| **SE Ranking** | SEO platform + AI search tracking | Subscription | ~$52/mo | [→ docs](docs/traditional-seo/se-ranking.md) |

---

## 🤖 AI Visibility & GEO APIs

APIs for tracking brand mentions, citations, and visibility across AI-generated answers (ChatGPT, Perplexity, Gemini, Google AI Overviews, etc.).

| API | Specialty | Pricing Model | Entry Price | Docs Page |
|-----|-----------|---------------|-------------|-----------|
| **Sellm** | GEO platform for AI brand visibility & optimization | Subscription | $89/mo (Basic) | [→ docs](docs/ai-seo/sellm.md) |
| **Cloro** | LLM & SERP scraping — real UI responses from ChatGPT, Perplexity, Gemini, etc. | Credit-based | $100/mo (250K credits) | [→ docs](docs/ai-seo/cloro.md) |
| **Scrunch AI** | Enterprise AI visibility with prompt-level monitoring | Subscription | $300/mo | [→ docs](docs/ai-seo/scrunch.md) |
| **Profound** | Enterprise GEO — deep AI answer analysis (Sequoia-backed) | Subscription | $499/mo | [→ docs](docs/ai-seo/profound.md) |
| **Otterly AI** | Affordable AI visibility with GEO audits | Subscription | $29/mo (Lite) | [→ docs](docs/ai-seo/otterly.md) |


---

## 🆓 Google Free APIs

First-party, free APIs from Google for search performance and page quality data.

| API | Specialty | Price | Docs Page |
|-----|-----------|-------|-----------|
| **Google Search Console API** | Clicks, impressions, CTR, position, index coverage | Free | [→ docs](docs/google-free/search-console.md) |
| **Google PageSpeed Insights API** | Core Web Vitals, Lighthouse scores, performance | Free | [→ docs](docs/google-free/pagespeed.md) |
| **Google Custom Search JSON API** | Programmatic Google search results | Free (100/day) / $5 per 1K | [→ docs](docs/google-free/custom-search.md) |

---

## 🕷 SERP Scraping & Data APIs

APIs for collecting raw, structured SERP data at scale.

| API | Specialty | Pricing Model | Docs Page |
|-----|-----------|---------------|-----------|
| **ScrapingBee** | SERP scraping with real browser rendering | Volume-based | [→ docs](docs/serp-scraping/scrapingbee.md) |

---

## 📊 Comparison Tables

### Traditional SEO APIs

| API | Backlink Index | Keyword DB | Site Audit | AI Features | Pricing Model |
|-----|---------------|------------|------------|-------------|---------------|
| DataForSEO | 562B+ | Extensive | ✅ | LLM Scraper, AI Optimization API | Pay-as-you-go |
| Ahrefs | 35T+ | 29B+ | ✅ | Brand Radar (add-on) | Subscription + units |
| Semrush | Large | 26B+ | ✅ (140+ checks) | AI Toolkit, Copilot | Subscription + units |
| Moz | ~40T links | 1.25B+ | Basic | Brand Authority | Row-based |
| Majestic | Largest independent | ❌ | ❌ | ❌ | Subscription |
| Serpstat | 1T+ | 7.11B+ | ✅ | Limited | Credit-based |
| SE Ranking | Good | Good | ✅ | AIO Tracker, AI Results Tracker | Subscription |

### AI Visibility / GEO APIs

| API | AI Engines Covered | Has REST API | Data Refresh | Entry Price |
|-----|--------------------|-------------|-------------|-------------|
| Sellm | ChatGPT, Perplexity, Gemini, Copilot, Grok, AI Mode, AI Overview, Google Search | ✅ Full REST API  | Real-time (on-demand) | $89/mo |
| Cloro | ChatGPT, Perplexity, Gemini, Copilot, Grok, AI Mode, AI Overview, Google Search | ✅ Full REST API | Real-time (on-demand) | $100/mo |
| Scrunch AI | ChatGPT, Claude, Perplexity, Gemini, Google AIO, AI Mode, Meta AI | ✅ | Daily / 3-day | $300/mo |
| Profound | 10+ (incl. Grok, DeepSeek, Claude) | ❌ | Varies | $499/mo |
| Otterly AI | ChatGPT, Google AIO/AI Mode, Perplexity, Gemini, Copilot | ❌ | Weekly | $29/mo |


---

## 🧭 Decision Framework

```
START
│
├─ Need traditional SEO data (keywords, backlinks, rankings)?
│   ├─ Building custom tools? → DataForSEO (pay-as-you-go, 50+ APIs)
│   ├─ Need best backlink data? → Ahrefs (35T+ index)
│   ├─ Want full marketing platform? → Semrush
│   ├─ Need affordable authority metrics? → Moz ($5/mo entry)
│   └─ Need historical link data? → Majestic (data since 2006)
│
├─ Need to scrape AI/LLM responses programmatically?
│   └─ YES → Sellm & Cloro (real UI responses, structured JSON, multi-model)
│
├─ Need to track brand visibility in AI answers?
│   ├─ Budget < $100/mo → Sellm Basic ($89)
│   ├─ $100–$500/mo → Sellm
│   └─ $500+/mo → Profound ($499+)
│
├─ Need free first-party Google data?
│   └─ → Google Search Console API + PageSpeed Insights API
│
└─ Need raw SERP data at scale?
    └─ → DataForSEO SERP API or ScrapingBee
```

---

## Contributing

Contributions are welcome! Please read the guidelines before submitting.

### Adding a new API

1. The tool **must have a public API** (REST endpoint, SDK, or programmatic data access)
2. Fork this repo and create a branch
3. Add a docs page in the appropriate category folder (`docs/<category>/<tool>.md`)
4. Follow the template structure used by existing docs pages
5. Add an entry to the relevant table in this README
6. Submit a Pull Request

### Updating existing entries

If pricing, features, or endpoints have changed, please submit a PR with sources.

### What does NOT belong here

- Dashboard-only tools without API access
- Tools that only offer CSV exports
- Affiliate-driven listicles without technical substance

---

## License

[MIT](LICENSE)

---

> **Disclaimer:** Pricing and features are accurate as of February 2026 based on publicly available information. Always verify on each provider's official website before purchasing.
