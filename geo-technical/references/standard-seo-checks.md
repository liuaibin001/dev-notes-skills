# Standard SEO Checks — Detailed Reference

Reference data for Security, URL Structure, and Mobile Optimization audit categories.
Used by the GEO Technical SEO Audit skill.

---

## Category 3: Security (10 points)

### 3.1 HTTPS Enforcement
- Site must load over HTTPS with valid, non-expired SSL/TLS certificate
- HTTP must 301-redirect to HTTPS
- No mixed content warnings (HTTP resources on HTTPS pages)

### 3.2 Security Headers
Check HTTP response headers:

| Header | Required Value | Purpose |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS |
| `Content-Security-Policy` | Appropriate policy | Prevents XSS |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME sniffing |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Prevents clickjacking |
| `Referrer-Policy` | `strict-origin-when-cross-origin` or stricter | Controls referrer data |
| `Permissions-Policy` | Appropriate restrictions | Controls browser features |

### Scoring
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

### 4.1 Clean URLs
- Human-readable: `/blog/seo-guide` not `/blog?id=12345`
- No session IDs in URLs
- Lowercase only, hyphens for word separation
- No special characters or encoded spaces

### 4.2 Logical Hierarchy
- URL path reflects site architecture: `/category/subcategory/page`
- Flat where appropriate — avoid unnecessary deep nesting
- Consistent pattern across the site

### 4.3 Redirect Chains
- No redirect chains (A -> B -> C); maximum 1 hop
- No redirect loops
- Use 301 (permanent) unless intentionally temporary

### 4.4 Parameter Handling
- URL parameters must not create duplicate indexable pages
- Use canonical tags or robots.txt Disallow for parameter variations
- Configure parameter handling in Google Search Console and Bing Webmaster Tools

### Scoring
| Check | Points |
|---|---|
| Clean, readable URLs | 2 |
| Logical hierarchy | 2 |
| No redirect chains (max 1 hop) | 2 |
| Parameter handling configured | 2 |

---

## Category 5: Mobile Optimization (10 points)

Google crawls all sites exclusively with mobile Googlebot. Mobile-first is mandatory.

### 5.1 Responsive Design
- Viewport meta tag: `<meta name="viewport" content="width=device-width, initial-scale=1">`
- No horizontal scrolling required
- No fixed-width layouts wider than viewport

### 5.2 Tap Targets
- Interactive elements at least 48x48 CSS pixels
- Minimum 8px spacing between tap targets
- Navigation usable on mobile

### 5.3 Font Sizes
- Base font at least 16px, no text requiring zoom
- WCAG AA contrast: 4.5:1 normal text, 3:1 large text

### 5.4 Mobile Content Parity
- All desktop content visible on mobile
- Avoid content hidden behind toggles that crawlers cannot expand
- Images and media must load on mobile

### Scoring
| Check | Points |
|---|---|
| Viewport meta tag correct | 3 |
| Responsive layout (no horizontal scroll) | 3 |
| Tap targets appropriately sized | 2 |
| Font sizes legible | 2 |
