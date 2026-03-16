---
name: writing-skills
description: Creates well-structured Skills (SKILL.md) for AI agents following official best practices. Handles frontmatter validation, progressive disclosure architecture, conciseness optimization, and reference file organization. Use when the user wants to create a new skill, write a SKILL.md, build agent instructions, package reusable prompts, or structure agent knowledge.
---

# Writing Skills

Create effective Skills that AI agents can discover and use. Every design decision should answer: "Does this justify its token cost?"

## Quick start workflow

```
Skill Creation Progress:
- [ ] Step 1: Identify what Claude doesn't already know
- [ ] Step 2: Write YAML frontmatter (name + description)
- [ ] Step 3: Write SKILL.md body (under 500 lines)
- [ ] Step 4: Split overflow into reference files
- [ ] Step 5: Add common patterns and examples
- [ ] Step 6: Review against checklist
```

## Step 1: Identify the gap

Before writing anything, complete a task WITHOUT a skill. Note what context you repeatedly provide. Only codify information Claude doesn't already have.

**Challenge each line:**
- "Does Claude really need this explanation?" → If yes, keep it
- "Can I assume Claude knows this?" → If yes, delete it
- "Does this paragraph justify its token cost?" → If no, compress it

## Step 2: YAML frontmatter

```yaml
---
name: processing-pdfs
description: Extracts text and tables from PDF files, fills forms, merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---
```

**`name` rules:**
- Max 64 characters
- Lowercase letters, numbers, hyphens only
- No XML tags, no reserved words (`anthropic`, `claude`)
- Prefer gerund form: `analyzing-data`, `managing-databases`, `testing-code`

**`description` rules:**
- Max 1024 characters, non-empty, no XML tags
- MUST be third person ("Processes files..." not "I help you..." or "You can use this to...")
- MUST include BOTH what it does AND when to use it
- Include trigger keywords users might say

**Good description example:**
```yaml
description: Analyzes Excel spreadsheets, creates pivot tables, generates charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

**Bad descriptions:**
```yaml
description: Helps with documents        # Too vague
description: I can process your data     # Wrong person
description: Processes data              # No trigger context
```

## Step 3: Write SKILL.md body

Target: **under 500 lines**. This is the single most important constraint.

**Structure template:**

```markdown
---
name: my-skill-name
description: Does X, Y, Z. Use when user mentions A, B, or C.
---

# Skill Title

[1-2 sentence overview — what this skill enables]

## Quick start

[Minimal working example — get to value fast]

## Core concepts

[Only concepts Claude doesn't already know]

## Common patterns

[2-4 patterns with input/output examples]

## Detailed references

[Links to reference files for deep content]
```

**Conciseness principle — compare:**

Good (~50 tokens):
````markdown
## Extract PDF text

```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

Bad (~150 tokens):
```markdown
## Extract PDF text

PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. There are many libraries available...
```

## Step 4: Progressive disclosure

When SKILL.md approaches 500 lines, split into reference files:

```
my-skill/
├── SKILL.md              # Main instructions (loaded when triggered)
├── reference.md          # API reference (loaded as needed)
├── examples.md           # Usage examples (loaded as needed)
└── scripts/
    └── validate.py       # Utility script (executed, not loaded)
```

**Rules:**
- All references ONE level deep from SKILL.md (no chains)
- Each reference file >100 lines gets a Contents section at top
- Name files descriptively: `form_validation_rules.md` not `doc2.md`
- Organize by domain: `reference/finance.md` not `docs/file1.md`

**Link from SKILL.md:**
```markdown
## Detailed references

**Form filling**: See [FORMS.md](FORMS.md) for complete guide
**API reference**: See [reference.md](reference.md) for all methods
**Examples**: See [examples.md](examples.md) for common patterns
```

## Step 5: Degrees of freedom

Match specificity to task fragility:

**High freedom** (multiple valid approaches):
```markdown
## Code review process
1. Analyze structure and organization
2. Check for potential bugs or edge cases
3. Suggest improvements for readability
```

**Low freedom** (fragile, must be exact):
```markdown
## Database migration
Run exactly this script:
python scripts/migrate.py --verify --backup
Do not modify the command or add additional flags.
```

## Step 6: Review checklist

See [references/checklist.md](references/checklist.md) for the complete quality checklist.

**Critical checks:**
- [ ] `name`: lowercase, hyphens, max 64 chars, gerund form
- [ ] `description`: third person, includes triggers, max 1024 chars
- [ ] SKILL.md body under 500 lines
- [ ] No explanations of things Claude already knows
- [ ] References are one level deep
- [ ] Consistent terminology throughout
- [ ] No time-sensitive information
- [ ] All file paths use forward slashes

## Common patterns

**Template pattern** for structured output — See [references/patterns.md](references/patterns.md)

**Examples pattern** for quality-dependent output — See [references/patterns.md](references/patterns.md)

**Workflow pattern** with feedback loops — See [references/patterns.md](references/patterns.md)

**Conditional workflow** for decision branching — See [references/patterns.md](references/patterns.md)

## Anti-patterns to avoid

- Offering too many library choices without a default
- Windows-style backslash paths (`scripts\helper.py`)
- Deeply nested file references (A → B → C)
- Vague names: `helper`, `utils`, `tools`
- Time-sensitive info: "If before August 2025, use old API"
- Inconsistent terminology: mixing "endpoint" / "URL" / "route" / "path"
- Over-explaining what Claude already knows

## Iterative development

**Best process:** Work with Claude A to create the skill → Test with Claude B on real tasks → Observe gaps → Refine with Claude A → Repeat.

See [references/iteration.md](references/iteration.md) for the full development workflow.
