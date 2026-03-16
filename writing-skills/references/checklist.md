# Quality review checklist

## Contents
- Core quality checks
- Code and scripts checks
- Testing checks

---

## Core quality checks

### Frontmatter
- [ ] `name` present and non-empty
- [ ] `name` max 64 characters
- [ ] `name` lowercase letters, numbers, hyphens only
- [ ] `name` uses gerund form (`analyzing-data`, not `data-analyzer`)
- [ ] `name` avoids reserved words (`anthropic`, `claude`)
- [ ] `description` present and non-empty
- [ ] `description` max 1024 characters
- [ ] `description` in third person ("Processes..." not "I help..." or "You can...")
- [ ] `description` includes what it does AND when to use it
- [ ] `description` includes trigger keywords users might say
- [ ] No XML tags in `name` or `description`

### Body
- [ ] SKILL.md body under 500 lines
- [ ] Starts with 1-2 sentence overview after frontmatter
- [ ] Has quick start or minimal working example early
- [ ] No explanations of things Claude already knows
- [ ] Every paragraph justifies its token cost
- [ ] Consistent terminology throughout (no mixing synonyms)
- [ ] No time-sensitive information ("If before August 2025...")
- [ ] All file paths use forward slashes, not backslashes

### Structure
- [ ] Follows progressive disclosure (main file + reference files)
- [ ] All reference files are one level deep (no chains A → B → C)
- [ ] Reference files >100 lines have a Contents section at top
- [ ] Reference files named descriptively (`form_rules.md` not `doc2.md`)
- [ ] Links to reference files use relative paths

### Content quality
- [ ] Degrees of freedom match task fragility
- [ ] Fragile operations have exact instructions (low freedom)
- [ ] Creative tasks allow flexibility (high freedom)
- [ ] Default library/tool choices provided (not "choose from A, B, or C")
- [ ] No vague names (`helper`, `utils`, `tools`)

## Code and scripts checks

- [ ] Utility scripts handle errors explicitly
- [ ] No magic numbers — all constants documented
- [ ] Validation scripts provide specific error messages
- [ ] Required packages listed (`pip install ...`, `npm install ...`)
- [ ] Execution intent clear ("Run X" vs "See X for reference")
- [ ] Scripts tested with expected inputs before inclusion

## Testing checks

- [ ] Skill tested with real tasks (not just reviewed)
- [ ] Edge cases considered (empty input, large files, missing data)
- [ ] Error paths documented where relevant
- [ ] Output examples match actual tool output
- [ ] Quick start example works end-to-end
