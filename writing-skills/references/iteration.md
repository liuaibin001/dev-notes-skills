# Iterative development workflow

## Contents
- Two-Claude method
- Feedback capture
- Refinement cycle
- Team adoption

---

## Two-Claude method

Use two separate Claude sessions to develop and test skills:

```
Claude A (Author)          Claude B (Tester)
    │                           │
    ├── Write SKILL.md          │
    │                           │
    │   ──── deploy ────►       │
    │                           ├── Run real tasks
    │                           ├── Note gaps and failures
    │                           │
    │   ◄── feedback ────       │
    │                           │
    ├── Refine SKILL.md         │
    │                           │
    │   ──── deploy ────►       │
    │                           ├── Re-test
    └── ...repeat...            └── ...until stable...
```

**Claude A** writes and refines the skill. **Claude B** tests it on real tasks without any extra context — if Claude B fails, the skill has gaps.

## Feedback capture

When testing with Claude B, track:

1. **What failed?** — Task Claude B couldn't complete
2. **What was missing?** — Context it needed but didn't have
3. **What was wrong?** — Incorrect instructions it followed
4. **What was wasteful?** — Tokens spent on obvious information

Record observations in a simple format:

```markdown
## Test: [task description]
- Result: pass / fail / partial
- Missing: [what context was needed]
- Excess: [what context was unnecessary]
- Fix: [what to change in SKILL.md]
```

## Refinement cycle

After each test round, apply fixes in priority order:

1. **Fix failures first** — Add missing critical context
2. **Remove waste** — Delete information Claude already knew
3. **Clarify ambiguity** — Tighten instructions that led to wrong choices
4. **Add examples** — For patterns where output quality was inconsistent

**Rule of three:** If the same issue appears in 3+ tests, it belongs in SKILL.md. If it appears once, it might be a one-off.

## Team adoption

When sharing skills with a team:

1. **Document the trigger** — Tell users exactly what phrases activate the skill
2. **Provide a test task** — Include one task they can run to verify the skill works
3. **Set expectations** — State what the skill does and doesn't cover
4. **Collect feedback** — Ask users to report gaps, then refine with the two-Claude method

**Skill versioning:** Use git to track changes. Commit messages should describe what gaps were fixed:

```
fix(skill): add error handling for empty PDF inputs
feat(skill): add form-filling workflow
refactor(skill): move API reference to separate file
```
