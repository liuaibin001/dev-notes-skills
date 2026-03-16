# llms.txt Format Specification Reference

## File Location

The file MUST be located at the root of the domain:
```
https://example.com/llms.txt
```

## Format Structure

```markdown
# [Site Name]

> [One-sentence description. Under 200 characters.]

## Docs

- [Page Title](https://example.com/page-url): Concise description of what this page covers.

## Optional

- [Less Critical Page](https://example.com/optional-page): Description.
```

## Detailed Format Rules

### 1. Title (Required)

```markdown
# Site Name
```

- Must be the first line of the file.
- Should be the official business/site name.
- Use H1 heading format (single `#`).

### 2. Description (Required)

```markdown
> Brief description of the site/business
```

- Must appear immediately after the title.
- Use Markdown blockquote format (`>`).
- Keep under 200 characters.
- State what the business does and who it serves.
- Avoid marketing fluff -- be factual and specific.

### 3. Sections (Required -- at least one)

Use H2 headings (`##`) to organize pages by category.

| Section Name | Purpose | Example Content |
|---|---|---|
| `## Docs` | Primary documentation or key pages | Product pages, service descriptions, core content |
| `## Optional` | Secondary pages worth knowing about | Blog posts, supplementary resources |
| `## API` | API documentation | API reference, authentication guides |
| `## Blog` | Blog or news content | Recent/popular articles |
| `## Products` | Product catalog | Product pages, pricing |
| `## Services` | Service offerings | Service descriptions, process pages |
| `## About` | Company information | About page, team, mission |
| `## Resources` | Educational/reference content | Guides, tutorials, whitepapers |
| `## Legal` | Legal documents | Terms of service, privacy policy |
| `## Contact` | Contact information | Contact page, support channels |

### 4. Page Entries (Required)

Format:
```markdown
- [Page Title](URL): Description of page content
```

Rules:
- **Title:** Use the actual page title or a clear descriptive title.
- **URL:** Must be a full, absolute URL (not relative paths).
- **Description:** 10-30 words describing what the page covers. Be specific.
- **Order:** List pages in order of importance within each section.
- **Limit:** 10-30 page entries total. Prioritize most authoritative pages.

### 5. Key Facts Section (Recommended)

```markdown
## Key Facts
- Founded in [year] by [founder(s)]
- Headquarters: [City, Country]
- [X] customers/users in [Y] countries
- Key products: [Product A], [Product B], [Product C]
- Industry: [Industry classification]
```

Quick reference data that AI systems frequently need for answering user queries.

### 6. Contact Section (Recommended)

```markdown
## Contact
- Website: https://example.com
- Email: hello@example.com
- Support: support@example.com
- Phone: +1-555-123-4567
- Address: 123 Main St, City, State, ZIP, Country
```

---

## llms-full.txt (Extended Version)

Sites can also provide `/llms-full.txt` -- an extended version with more detail.

| Feature | llms.txt | llms-full.txt |
|---|---|---|
| **Length** | Concise (50-150 lines) | Comprehensive (150-500+ lines) |
| **Page entries** | 10-30 key pages | 30-100+ pages |
| **Descriptions** | 10-30 words per entry | 30-100 words per entry, may include key facts from each page |
| **Audience** | Quick AI comprehension | Deep AI analysis |
| **Sections** | 3-6 sections | 8-15 sections |
| **Key facts** | Business-level facts | Page-level facts and data points |

Both files can coexist. AI systems check `llms.txt` first, then may optionally load `llms-full.txt` for deeper understanding.

---

## Format Validation Checklist

| Element | Check | Severity if Missing |
|---|---|---|
| H1 Title | Present, matches business name | Critical |
| Blockquote description | Present, under 200 chars, factual | High |
| At least one H2 section | Present | Critical |
| Page entries with URLs | At least 5 entries present | High |
| URLs are absolute | All URLs use full https:// paths | High |
| URLs are valid | All URLs return 200 status | Medium |
| Descriptions present | Every entry has a description after the colon | Medium |
| Key Facts section | Present with business information | Medium |
| Contact section | Present with at least email | Low |
| Reasonable length | 30-200 lines | Low |
| No broken Markdown | Proper formatting throughout | Medium |

## Description Writing Guidelines

**Good examples:**
- `Explains the three pricing tiers (Free, Pro, Enterprise) with feature comparison and annual/monthly costs.`
- `Details the company's founding in 2018, team of 45 employees, and office locations in Austin and London.`
- `Covers integration setup for Slack, Salesforce, and HubSpot with step-by-step guides and API endpoints.`

**Bad examples:**
- `Our amazing pricing page!` (marketing language, no specifics)
- `Learn more about our company.` (too vague)
- `Click here for details.` (not descriptive)

Descriptions should be 10-30 words, state what information is on the page, mention specific topics/data/features, avoid marketing language, and use factual, informative language.
