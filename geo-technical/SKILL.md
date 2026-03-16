---
name: geo-technical
description: >
  Performs technical SEO audits with GEO-specific checks covering crawlability,
  indexability, Core Web Vitals, SSR, page speed, and AI crawler access.
  Scores 8 categories out of 100 and generates a structured audit report.
  Use when the user wants a technical SEO audit, mentions crawlability,
  Core Web Vitals, server-side rendering, page speed, or AI crawler access issues.
allowed-tools: Read, Grep, Glob, Bash, WebFetch, Write
---

# GEO Technical SEO Audit

Technical SEO is the foundation of both traditional search and AI search citation. This skill audits 8 categories of technical health with GEO-specific focus on **server-side rendering** (AI crawlers do not execute JavaScript) and **AI crawler access**.

## Quick Start

- [ ] Collect target URL (homepage + 2-3 key inner pages)
- [ ] Fetch each page with curl/WebFetch for raw HTML and HTTP headers
- [ ] Fetch robots.txt and XML sitemap
- [ ] Run through all 8 audit categories
- [ ] Score each category using rubrics below
- [ ] Generate `GEO-TECHNICAL-AUDIT.md` with results

---

## Category 1: Crawlability (15 points)

### 1.1 robots.txt Validity
- Fetch `https://[domain]/robots.txt`
- Check syntax: proper `User-agent`, `Allow`, `Disallow` directives
- Verify sitemap reference: `Sitemap: https://[domain]/sitemap.xml`

### 1.2 AI Crawler Access (CRITICAL for GEO)
Check robots.txt for directives targeting these AI crawlers:

| Crawler | User-Agent | Platform |
|---|---|---|
| GPTBot | GPTBot | ChatGPT / OpenAI |
| Google-Extended | Google-Extended | Gemini / Google AI training |
| Googlebot | Googlebot | Google Search + AI Overviews |
| Bingbot | bingbot | Bing Copilot + ChatGPT (via Bing) |
| PerplexityBot | PerplexityBot | Perplexity AI |
| ClaudeBot | ClaudeBot | Anthropic Claude |
| Amazonbot | Amazonbot | Alexa / Amazon AI |
| CCBot | CCBot | Common Crawl (used by many AI models) |
| FacebookBot | FacebookExternalHit | Meta AI |
| Bytespider | Bytespider | TikTok / ByteDance AI |
| Applebot-Extended | Applebot-Extended | Apple Intelligence |

**Scoring:**
- All major AI crawlers allowed: 5 pts
- Some blocked but Googlebot + Bingbot allowed: 3 pts
- GPTBot or PerplexityBot blocked: 1 pt (significant GEO impact)
- Googlebot blocked: 0 pts (fatal)

**Note**: Blocking Google-Extended does NOT block Googlebot — it only controls AI training data usage. However, it may reduce presence in AI Overviews.

### 1.3 XML Sitemaps
- Validate XML syntax and check for `<lastmod>` dates
- Count URLs vs expected indexable pages
- Verify sitemap URLs return 200 (sample check)

### 1.4 Crawl Depth
- Important pages reachable within 3 clicks from homepage
- Pages at depth 4+ get less crawl budget and fewer AI citations

### 1.5 Noindex Management
- Check for erroneous `<meta name="robots" content="noindex">` or `X-Robots-Tag: noindex`

**Category Scoring:**
| Check | Points |
|---|---|
| robots.txt valid and complete | 3 |
| AI crawlers allowed | 5 |
| XML sitemap present and valid | 3 |
| Crawl depth within 3 clicks | 2 |
| No erroneous noindex directives | 2 |

---

## Category 2: Indexability (12 points)

### 2.1 Canonical Tags
- Every indexable page needs self-referencing `<link rel="canonical">`
- No conflicting canonicals (HTML vs HTTP header) or canonical chains

### 2.2 Duplicate Content
- www vs non-www, HTTP vs HTTPS, trailing slash — one must redirect to the other
- Parameter-based duplicates handled

### 2.3 Pagination
- Check `rel="next"`/`rel="prev"` (Bing still uses these)
- Paginated pages with unique content should not be noindexed

### 2.4 Hreflang (international sites)
- Reciprocal hreflang tags, x-default fallback, valid language/region codes

### 2.5 Index Bloat
- Compare indexed page count to actual valuable content pages

**Category Scoring:**
| Check | Points |
|---|---|
| Canonical tags correct | 3 |
| No duplicate content issues | 3 |
| Pagination handled correctly | 2 |
| Hreflang correct (if applicable) | 2 |
| No index bloat | 2 |

---

## Category 3: Security (10 points)

HTTPS enforcement, valid certificate, no mixed content, and security headers (HSTS, CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy).

> Full checklist and header values: [references/standard-seo-checks.md](references/standard-seo-checks.md#category-3-security-10-points)

**Category Scoring:**
| Check | Points |
|---|---|
| HTTPS enforced with valid cert | 4 |
| HSTS header present | 2 |
| X-Content-Type-Options | 1 |
| X-Frame-Options | 1 |
| Referrer-Policy | 1 |
| Content-Security-Policy | 1 |

---

## Category 4: URL Structure (8 points)

Clean human-readable URLs, logical hierarchy, no redirect chains (max 1 hop), and proper parameter handling.

> Full checklist: [references/standard-seo-checks.md](references/standard-seo-checks.md#category-4-url-structure-8-points)

**Category Scoring:**
| Check | Points |
|---|---|
| Clean, readable URLs | 2 |
| Logical hierarchy | 2 |
| No redirect chains (max 1 hop) | 2 |
| Parameter handling configured | 2 |

---

## Category 5: Mobile Optimization (10 points)

Responsive design, viewport meta tag, tap targets (48x48px min), legible fonts, and full content parity with desktop.

> Full checklist: [references/standard-seo-checks.md](references/standard-seo-checks.md#category-5-mobile-optimization-10-points)

**Category Scoring:**
| Check | Points |
|---|---|
| Viewport meta tag correct | 3 |
| Responsive layout (no horizontal scroll) | 3 |
| Tap targets appropriately sized | 2 |
| Font sizes legible | 2 |

---

## Category 6: Core Web Vitals (15 points)

### Metrics and Thresholds (75th percentile field data)

| Metric | Good | Needs Improvement | Poor |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | < 2.5s | 2.5s - 4.0s | > 4.0s |
| **INP** (Interaction to Next Paint) | < 200ms | 200ms - 500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 0.1 - 0.25 | > 0.25 |

### Estimating Without CrUX Data
- **LCP**: Check largest above-fold element (image size/format, web font loading, TTFB)
- **INP**: Check for heavy JS, long tasks (>50ms), third-party scripts
- **CLS**: Check images without width/height, dynamically inserted above-fold content, font swap shifts

### Common Fixes
- **LCP**: Optimize hero images (WebP/AVIF, preload), reduce TTFB (<800ms), eliminate render-blocking resources
- **INP**: Break long tasks (`scheduler.yield()`), reduce third-party JS, use `content-visibility: auto`
- **CLS**: Always set image/video dimensions, reserve ad/embed space, use `font-display: swap` with size-adjusted fallbacks

**Category Scoring:**
| Check | Points |
|---|---|
| LCP < 2.5s | 5 |
| INP < 200ms | 5 |
| CLS < 0.1 | 5 |

---

## Category 7: Server-Side Rendering (15 points) — CRITICAL FOR GEO

AI crawlers (GPTBot, PerplexityBot, ClaudeBot, etc.) do **not execute JavaScript**. Client-rendered content is invisible to them.

### Detection
1. Fetch with curl (no JS execution): `curl -s [URL]`
2. If key content (headings, body text, product info) is missing from raw HTML, the site relies on client-side rendering

### What to Check in Raw HTML
- Main content text (article body, product descriptions)
- H1/H2/H3 headings
- JSON-LD structured data
- Title, description, canonical, OG meta tags
- Internal navigation links

### SSR Solutions
| Framework | SSR Solution |
|---|---|
| React | Next.js, Remix, Gatsby (SSG) |
| Vue | Nuxt.js |
| Angular | Angular Universal |
| Svelte | SvelteKit |
| Generic | Prerender.io, Rendertron |

### Scoring Detail
- All key content server-rendered: 15 pts
- Main content SSR but some elements JS-only: 10 pts
- Critical content requires JS: 5 pts
- Entire page client-rendered (empty body): 0 pts

**Category Scoring:**
| Check | Points |
|---|---|
| Main content in raw HTML | 8 |
| Meta tags + structured data in raw HTML | 4 |
| Internal links in raw HTML | 3 |

---

## Category 8: Page Speed & Server Performance (15 points)

### 8.1 TTFB
- Target: < 800ms (ideally < 200ms)
- Measure: `curl -o /dev/null -s -w 'TTFB: %{time_starttransfer}s\n' [URL]`

### 8.2 Resource Optimization
- Total page weight < 2MB (critical pages < 1MB)
- Gzip/brotli compression enabled
- CSS and JS minified

### 8.3 Image Optimization
- WebP/AVIF preferred; images sized to display dimensions
- Below-fold images: `loading="lazy"`; above-fold images: do NOT lazy load
- Explicit width/height attributes to prevent CLS

### 8.4 JavaScript
- Code-split per page; bundles < 200KB compressed (> 500KB is critical)
- Third-party scripts load with `async` or `defer`
- No render-blocking resources in `<head>`

### 8.5 Caching & CDN
- Static assets: `Cache-Control: max-age=31536000` with content-hashed filenames
- HTML: short cache or `no-cache` with ETag/Last-Modified validation
- CDN headers to check: `CF-Ray` (Cloudflare), `X-Cache` (CloudFront), `X-Served-By` (Fastly)

**Category Scoring:**
| Check | Points |
|---|---|
| TTFB < 800ms | 3 |
| Page weight < 2MB | 2 |
| Images optimized (format, size, lazy) | 3 |
| JS bundles < 200KB compressed | 2 |
| Compression enabled (gzip/brotli) | 2 |
| Cache headers on static resources | 2 |
| CDN in use | 1 |

---

## IndexNow Protocol

IndexNow lets sites notify search engines instantly on content changes. Supported by Bing, Yandex, Seznam, Naver. ChatGPT and Bing Copilot both use Bing's index, so faster Bing indexing means faster AI visibility.

### Check
1. Look for key file: `https://[domain]/.well-known/indexnow-key.txt`
2. Check if CMS has IndexNow plugin
3. Recommend implementation if missing

---

## Overall Scoring

| Category | Max Points | Weight |
|---|---|---|
| Crawlability | 15 | Core foundation |
| Indexability | 12 | Core foundation |
| Security | 10 | Trust signal |
| URL Structure | 8 | Crawl efficiency |
| Mobile Optimization | 10 | Google requirement |
| Core Web Vitals | 15 | Ranking signal |
| Server-Side Rendering | 15 | GEO critical |
| Page Speed & Server | 15 | Performance |
| **Total** | **100** | |

### Score Interpretation
- **90-100**: Excellent — technically sound for both SEO and GEO
- **70-89**: Good — minor issues, fundamentally solid
- **50-69**: Needs Work — significant technical debt
- **30-49**: Poor — major issues blocking visibility
- **0-29**: Critical — fundamental failures requiring immediate action

---

## Output Format

Generate **GEO-TECHNICAL-AUDIT.md**:

```markdown
# GEO Technical SEO Audit — [Domain]
Date: [Date]

## Technical Score: XX/100

## Score Breakdown
| Category | Score | Status |
|---|---|---|
| Crawlability | XX/15 | Pass/Warn/Fail |
| Indexability | XX/12 | Pass/Warn/Fail |
| Security | XX/10 | Pass/Warn/Fail |
| URL Structure | XX/8 | Pass/Warn/Fail |
| Mobile Optimization | XX/10 | Pass/Warn/Fail |
| Core Web Vitals | XX/15 | Pass/Warn/Fail |
| Server-Side Rendering | XX/15 | Pass/Warn/Fail |
| Page Speed & Server | XX/15 | Pass/Warn/Fail |

Status: Pass = 80%+ of category points, Warn = 50-79%, Fail = <50%

## AI Crawler Access
| Crawler | User-Agent | Status | Recommendation |
|---|---|---|---|
| GPTBot | GPTBot | Allowed/Blocked | [Action] |
| Googlebot | Googlebot | Allowed/Blocked | [Action] |
[Continue for all AI crawlers]

## Critical Issues (fix immediately)
[List with specific page URLs and what is wrong]

## Warnings (fix this month)
[List with details]

## Recommendations (optimize this quarter)
[List with details]

## Detailed Findings
[Per-category breakdown with evidence]
```
