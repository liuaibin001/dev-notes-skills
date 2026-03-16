---
name: geo-llmstxt
description: Analyzes and generates llms.txt files for websites following the emerging AI-readable site summary standard. Can validate existing files with scoring or generate new ones by crawling. Use when the user mentions llms.txt, wants to create or check an AI-readable site summary, or asks about helping LLMs understand a website.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - Write
---

# llms.txt Analysis and Generation

Handles the `llms.txt` standard -- a convention that lets websites provide structured guidance to AI systems about their content and structure, analogous to `robots.txt` but telling AI what IS most useful.

## Quick Start

1. [ ] Determine mode: **Analysis** (existing file) or **Generation** (new file)
2. [ ] Fetch `[domain]/llms.txt` and `[domain]/llms-full.txt`
3. [ ] **Analysis:** Validate format, assess quality, compare against site content, score and report
4. [ ] **Generation:** Crawl site, prioritize pages, write descriptions, assemble file, validate
5. [ ] Output report (`GEO-LLMSTXT-ANALYSIS.md` or `GEO-LLMSTXT-GENERATION.md`)

> Full format specification: [references/format-spec.md](references/format-spec.md)

---

## Format Overview

```markdown
# [Site Name]

> [One-sentence description. Under 200 characters.]

## Docs

- [Page Title](https://example.com/page): Description of what this page covers.

## Optional

- [Less Critical Page](https://example.com/page): Description.
```

Key rules: H1 title first, blockquote description second, H2 sections with `- [Title](absolute-URL): description` entries. Target 10-30 entries, 50-150 lines total. See [format-spec.md](references/format-spec.md) for section names, validation checklist, and llms-full.txt comparison.

---

## Analysis Mode

When checking an existing llms.txt file:

### Step 1: Fetch the File

1. Use WebFetch to retrieve `[domain]/llms.txt`.
2. Also check for `[domain]/llms-full.txt`.
3. Record HTTP status: 200 (proceed), 404 (recommend generation), 403 (flag misconfiguration), 301/302 (follow redirect).

### Step 2: Validate Format

Check against the validation checklist in [format-spec.md](references/format-spec.md). Key elements: H1 title, blockquote description, H2 sections, page entries with absolute URLs, descriptions after colons.

### Step 3: Assess Content Quality

Rate on three dimensions:

**Completeness (0-100):** Covers all major site sections? Includes highest-traffic pages? Has Key Facts? Includes recent content?

**Accuracy (0-100):** Descriptions match page content? URLs valid? Key Facts verifiable and current? Business description accurate?

**Usefulness (0-100):** AI could understand the site from this alone? Descriptions differentiate pages? Citation-worthy pages highlighted? Logical organization?

**Overall Score** = (Completeness x 0.40) + (Accuracy x 0.35) + (Usefulness x 0.25)

### Step 4: Compare Against Site Content

1. Crawl the site's main navigation and sitemap.
2. Identify important pages NOT listed in llms.txt.
3. Check for broken or redirected URLs.
4. Verify business description matches current homepage messaging.
5. Flag stale entries.

---

## Generation Mode

When creating a new llms.txt from scratch:

### Step 1: Site Discovery

1. Fetch homepage -- extract site name (from `<title>`, `og:site_name`, or H1), business description, navigation links, footer links.
2. Fetch `/sitemap.xml` to discover all public pages.
3. Identify primary business type (SaaS, E-commerce, Local, Publisher, Agency).

### Step 2: Page Prioritization

**Always include:** Homepage, About page, Pricing (if exists), top 3-5 product/service pages, Contact, Documentation landing page.

**Include if quality:** Top blog posts, case studies, key guides, FAQ, Careers (large companies).

**Skip:** Thin category/tag pages, pagination, login/signup, legal boilerplate, duplicates, minimal-content pages.

### Step 3: Write Descriptions

For each page, fetch content and write a 10-30 word description that states what information is on the page, mentions specific topics/data/features, and avoids marketing language.

### Step 4: Compile Key Facts

Gather from the site: year founded, founders, HQ location, employee count, customer/user count, top 3-5 products/services, industry, notable clients, differentiators, recent milestones.

### Step 5: Assemble the File

```markdown
# [Site Name]

> [What the business does, who it serves, primary value. Under 200 chars.]

## Docs

- [Most Important Page](https://example.com/page): Key content description.
- [Second Page](https://example.com/page-2): Content description.

## Products

- [Product A](https://example.com/product-a): Features, target users, pricing model.

## Resources

- [Guide Title](https://example.com/guide): Guide covering [topic] with practical examples.

## Key Facts

- Founded in [year] by [name(s)]
- Headquartered in [City, Country]
- [Specific metric]
- Industry: [Classification]

## Contact

- Website: https://example.com
- Email: [primary contact email]
- Support: [support URL or email]
```

### Step 6: Validate

1. Verify all URLs return 200.
2. Confirm 10-30 total entries.
3. Check no description exceeds 50 words.
4. Verify file is 50-150 lines.
5. Ensure clean Markdown formatting.

---

## Output Format

### Analysis Mode

Generate `GEO-LLMSTXT-ANALYSIS.md`:

```markdown
# llms.txt Analysis: [Domain]

**Analysis Date:** [Date]
**llms.txt Status:** [Found at URL / Not Found / Error]
**llms-full.txt Status:** [Found / Not Found]

---

## Overall llms.txt Score: [X]/100

| Dimension | Score |
|---|---|
| Completeness | [X]/100 |
| Accuracy | [X]/100 |
| Usefulness | [X]/100 |

---

## Format Validation

| Element | Status | Notes |
|---|---|---|
| H1 Title | [Pass/Fail] | [Notes] |
| Description blockquote | [Pass/Fail] | [Notes] |
| H2 Sections | [Pass/Fail] | [X sections found] |
| Page entries | [Pass/Fail] | [X entries found] |
| URL validity | [Pass/Fail] | [X broken URLs] |
| Entry descriptions | [Pass/Fail] | [X missing descriptions] |
| Key Facts | [Pass/Fail] | [Notes] |
| Contact section | [Pass/Fail] | [Notes] |

---

## Missing Pages

1. [Page Title](URL) -- [Why it should be included]

## Improvement Recommendations

1. [Specific recommendation]

## Suggested Updated llms.txt

[Complete rewritten llms.txt if significant improvements needed]
```

### Generation Mode

Output the complete `llms.txt` file content ready for deployment. Also output `GEO-LLMSTXT-GENERATION.md` covering:
- Pages discovered vs. selected
- Prioritization rationale
- Borderline pages to consider adding later
- Recommended update frequency

---

## Best Practices

1. **Update regularly.** Monthly for active blogs, quarterly for stable sites.
2. **Lead with strongest content.** Most authoritative pages first in each section.
3. **Be specific in descriptions.** "3,000-word guide to React Server Components with code examples" beats "React guide."
4. **Highlight differentiators.** Unique data, original research, exclusive features.
5. **Keep it concise.** Scannable in under 60 seconds. Save detail for llms-full.txt.
6. **Use absolute URLs.** Always full `https://` paths.
7. **Test after deployment.** Verify accessible at `https://domain.com/llms.txt` with no redirects.
8. **Coordinate with robots.txt.** Listed pages must not be blocked for AI crawlers.
9. **Mirror site structure.** Section names should correspond to main navigation.
10. **Avoid sensitive pages.** No internal tools, admin panels, or sensitive information.
