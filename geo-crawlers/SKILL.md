---
name: geo-crawlers
description: >
  Analyzes a website's robots.txt, meta tags, and HTTP headers to determine which AI crawlers
  (GPTBot, ClaudeBot, PerplexityBot, etc.) can access the site. Produces an access map, AI
  visibility score, and actionable recommendations. Use when auditing AI crawler access,
  diagnosing why a site is invisible in AI search results, checking robots.txt for AI bot
  blocks, or optimizing a site for GEO (Generative Engine Optimization).
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - Write
---

# AI Crawler Access Analysis

Analyzes whether AI crawlers can reach a website's content. Crawler access is the foundational technical requirement for GEO -- if AI crawlers are blocked, content cannot appear in AI-generated responses regardless of quality.

## Quick Start

1. [ ] Fetch and parse `robots.txt` for the target domain
2. [ ] Map each AI crawler's access status (Allowed / Blocked / Not Mentioned)
3. [ ] Check sample pages for meta robots tags and X-Robots-Tag headers
4. [ ] Check for AI-specific files (llms.txt, ai-plugin.json, ai.txt)
5. [ ] Assess JavaScript rendering requirements
6. [ ] Calculate AI Visibility Score
7. [ ] Generate `GEO-CRAWLER-ACCESS.md` report with recommendations

> For detailed per-crawler info (user-agent strings, operators, impact, recommendations), see [references/crawler-database.md](references/crawler-database.md).

---

## Recommendation Matrix

| Crawler | Tier | Rec. | Reason |
|---|---|---|---|
| GPTBot | 1 | **ALLOW** | Powers ChatGPT Search (300M+ users) |
| OAI-SearchBot | 1 | **ALLOW** | Search-only, no training use |
| ChatGPT-User | 1 | **ALLOW** | User-initiated browsing |
| ClaudeBot | 1 | **ALLOW** | Claude web search and analysis |
| PerplexityBot | 1 | **ALLOW** | Best referral traffic AI search |
| Google-Extended | 2 | **ALLOW** | Gemini features; no search rank impact |
| GoogleOther | 2 | **ALLOW** | Google AI research |
| Applebot-Extended | 2 | **ALLOW** | Apple Intelligence (2B+ devices) |
| Amazonbot | 2 | **ALLOW** | Alexa and Amazon AI |
| FacebookBot | 2 | **ALLOW** | Meta AI (3B+ app users) |
| CCBot | 3 | Context | Training data only |
| anthropic-ai | 3 | Context | Training data only |
| Bytespider | 3 | **BLOCK** | Aggressive crawler, low benefit |
| cohere-ai | 3 | Context | Training data only |

### Maximum AI Visibility robots.txt

```
# AI Crawlers - ALLOWED for AI search visibility
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: anthropic-ai
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: GoogleOther
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: Amazonbot
Allow: /

User-agent: FacebookBot
Allow: /

# AI Crawlers - BLOCKED (aggressive/low value)
User-agent: Bytespider
Disallow: /

User-agent: CCBot
Disallow: /
```

---

## Analysis Procedure

### Step 1: Fetch and Parse robots.txt

1. Use WebFetch to retrieve `[domain]/robots.txt`.
2. Parse all User-agent directives and their associated Allow/Disallow rules.
3. For each AI crawler in the matrix above:
   - Check for a specific User-agent block for that crawler
   - Check for a wildcard (`User-agent: *`) block that would apply
   - Determine effective access: **Allowed**, **Blocked**, or **Not Mentioned** (inherits wildcard rules)
4. Note any `Crawl-delay` directives.
5. Check for `Sitemap` directives (AI crawlers use these for discovery).

### Step 2: Check Meta Robots Tags

For 5-10 key pages, fetch HTML and check for:
- `<meta name="robots" content="noindex">` -- blocks all bots
- `<meta name="robots" content="nofollow">` -- prevents link following
- `<meta name="robots" content="noai">` -- blocks AI use
- `<meta name="robots" content="noimageai">` -- blocks AI image training
- Bot-specific: `<meta name="GPTBot" content="noindex">`

Record any page-level overrides of robots.txt directives.

### Step 3: Check HTTP Headers

For the same sample pages, check response headers for:
- `X-Robots-Tag: noindex`
- `X-Robots-Tag: noai`
- `X-Robots-Tag: noimageai`
- Bot-specific: `X-Robots-Tag: GPTBot: noindex`

HTTP headers override meta tags and apply to non-HTML resources.

### Step 4: Check for AI-Specific Files

1. `/llms.txt` (emerging standard for AI crawler guidance)
2. `/.well-known/ai-plugin.json` (OpenAI plugin manifest)
3. `/ai.txt` (proposed standard, similar to ads.txt for AI)

Record presence/absence of each file.

### Step 5: Assess JavaScript Rendering

If the site is an SPA or heavily JS-rendered, flag it. Most AI crawlers (GPTBot, ClaudeBot, PerplexityBot) have limited JS rendering. Googlebot has full JS rendering. Check for SSR/SSG as mitigations.

---

## Output Format

Generate a file called `GEO-CRAWLER-ACCESS.md`:

```markdown
# AI Crawler Access Report: [Domain]

**Analysis Date:** [Date]
**Domain:** [Domain]
**robots.txt Status:** [Found/Not Found/Error]

---

## Crawler Access Summary

| Crawler | Operator | Tier | Status | Impact |
|---|---|---|---|---|
| GPTBot | OpenAI | 1 | [Allowed/Blocked/Not Mentioned] | [Impact] |
| OAI-SearchBot | OpenAI | 1 | [Status] | [Impact] |
| ChatGPT-User | OpenAI | 1 | [Status] | [Impact] |
| ClaudeBot | Anthropic | 1 | [Status] | [Impact] |
| PerplexityBot | Perplexity | 1 | [Status] | [Impact] |
| Google-Extended | Google | 2 | [Status] | [Impact] |
| GoogleOther | Google | 2 | [Status] | [Impact] |
| Applebot-Extended | Apple | 2 | [Status] | [Impact] |
| Amazonbot | Amazon | 2 | [Status] | [Impact] |
| FacebookBot | Meta | 2 | [Status] | [Impact] |
| CCBot | Common Crawl | 3 | [Status] | [Impact] |
| anthropic-ai | Anthropic | 3 | [Status] | [Impact] |
| Bytespider | ByteDance | 3 | [Status] | [Impact] |
| cohere-ai | Cohere | 3 | [Status] | [Impact] |

## AI Visibility Score: [X]/100

**Tier 1 Access:** [X/5 crawlers allowed]
**Tier 2 Access:** [X/5 crawlers allowed]
**Tier 3 Access:** [X/4 crawlers allowed]

---

## Critical Issues

[List any Tier 1 crawlers that are blocked]

## Recommendations

### Immediate Actions
[Specific robots.txt changes needed]

### robots.txt Recommendation
[Complete recommended robots.txt content for AI crawlers]

### Additional Technical Findings
- **Meta Robots Tags:** [Findings]
- **X-Robots-Tag Headers:** [Findings]
- **JavaScript Rendering:** [Assessment]
- **llms.txt:** [Present/Absent]
- **Sitemap Accessibility:** [Assessment]
```

---

## Scoring

| Component | Weight | Scoring |
|---|---|---|
| Tier 1 Crawlers Allowed | 50% | 20 pts per crawler (5 crawlers, scaled to 50) |
| Tier 2 Crawlers Allowed | 25% | 20 pts per crawler (5 crawlers, scaled to 25) |
| No Blanket AI Blocks | 15% | Full points if no `User-agent: *` Disallow: / and no noai meta tags |
| AI-Specific Files Present | 10% | 5 pts for llms.txt, 5 pts for sitemap accessible to AI crawlers |

Final score = sum of all weighted components, capped at 100.
