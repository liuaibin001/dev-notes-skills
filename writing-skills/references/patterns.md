# Skill authoring patterns

## Contents
- Template pattern
- Examples pattern
- Workflow with feedback loop
- Conditional workflow
- Domain-specific organization
- Utility scripts

---

## Template pattern

Provide output templates. Match strictness to requirements.

**Strict** (API responses, data formats):
````markdown
## Report structure

ALWAYS use this exact template:

```markdown
# [Analysis Title]

## Executive summary
[One-paragraph overview]

## Key findings
- Finding 1 with data
- Finding 2 with data

## Recommendations
1. Actionable recommendation
2. Actionable recommendation
```
````

**Flexible** (when adaptation is useful):
````markdown
## Report structure

Sensible default format — adjust sections as needed:

```markdown
# [Analysis Title]
## Executive summary
## Key findings
## Recommendations
```
````

## Examples pattern

When output quality depends on seeing examples, provide input/output pairs:

````markdown
## Commit message format

**Example 1:**
Input: Added user authentication with JWT tokens
Output:
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```

**Example 2:**
Input: Fixed bug where dates displayed incorrectly
Output:
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```

Follow this style: type(scope): brief description, then detailed explanation.
````

## Workflow with feedback loop

Break complex tasks into steps with validation. Include a copyable checklist.

````markdown
## Document editing workflow

Copy this checklist:

```
- [ ] Step 1: Make edits to document
- [ ] Step 2: Validate changes
- [ ] Step 3: Fix any errors found
- [ ] Step 4: Re-validate (repeat until pass)
- [ ] Step 5: Build output
```

**Step 1:** Edit `word/document.xml`

**Step 2:** Validate: `python scripts/validate.py unpacked_dir/`

**Step 3:** If validation fails, review errors, fix XML, return to Step 2

**Step 4:** Only proceed when validation passes

**Step 5:** Rebuild: `python scripts/pack.py unpacked_dir/ output.docx`
````

The validation loop catches errors early. This pattern greatly improves output quality.

## Conditional workflow

Guide through decision points:

```markdown
## Document modification

1. Determine type:
   **Creating new?** → Follow "Creation workflow"
   **Editing existing?** → Follow "Editing workflow"

2. Creation workflow:
   - Use docx-js library
   - Build from scratch
   - Export to .docx

3. Editing workflow:
   - Unpack existing document
   - Modify XML directly
   - Validate after each change
   - Repack when complete
```

If workflows become large, push them into separate files.

## Domain-specific organization

For skills with multiple domains, split by domain to avoid loading irrelevant context:

```
bigquery-skill/
├── SKILL.md
└── reference/
    ├── finance.md    (revenue, billing)
    ├── sales.md      (pipeline, accounts)
    ├── product.md    (API usage, features)
    └── marketing.md  (campaigns, attribution)
```

In SKILL.md, add quick search guidance:
````markdown
## Available datasets

**Finance**: Revenue, ARR → See [reference/finance.md](reference/finance.md)
**Sales**: Pipeline, accounts → See [reference/sales.md](reference/sales.md)

## Quick search

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
```
````

## Utility scripts

Pre-made scripts are more reliable than generated code, save tokens, and ensure consistency.

**Make execution intent clear:**
- "Run `analyze.py` to extract fields" → execute
- "See `analyze.py` for the algorithm" → read as reference

**Script documentation pattern:**
````markdown
## Utility scripts

**analyze_form.py**: Extract form fields from PDF
```bash
python scripts/analyze_form.py input.pdf > fields.json
```

Output format:
```json
{"field_name": {"type": "text", "x": 100, "y": 200}}
```

**validate.py**: Check for errors
```bash
python scripts/validate.py fields.json
# Returns: "OK" or lists specific conflicts
```
````

**Script best practices:**
- Handle errors explicitly, don't punt to Claude
- Document all constants (no magic numbers)
- Make validation scripts verbose with specific error messages
- List required packages: `pip install pypdf`

## Verifiable intermediate outputs

For complex tasks, use plan-validate-execute pattern:

```
analyze → create plan file → validate plan → execute → verify
```

This catches errors before changes are applied. Use when: batch operations, destructive changes, complex validation, high-stakes operations.
