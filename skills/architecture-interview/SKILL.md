---
name: architecture-interview
description: Ask one high-impact clarification question at a time when ambiguity could change architecture, lifecycle behavior, data model, public API, user-visible behavior, test strategy, rollback, security, or production risk. Use when the user says interview me, ask questions, clarify unknowns, one question at a time, or when proceeding would require guessing on a high-impact decision.
---

# Architecture Interview

Ask only questions whose answers would materially change the work. This skill is for high-leverage clarification, not preference gathering.

## Question Filter

A question is worth asking only if the answer could change:

- Architecture
- Lifecycle or concurrency behavior
- Data model or type/interface boundary
- Public API
- User-visible behavior
- Test strategy
- Rollback strategy
- Security posture
- Production risk

If the ambiguity is reversible and low-impact, choose a conservative default and continue.

## Workflow

1. Identify remaining ambiguities from the prompt, code, docs, tests, or prior plan.
2. Rank them by cost of being wrong.
3. Ask the highest-impact question first.
4. Explain why it matters and what would change depending on the answer.
5. After the user answers, update the current plan and ask the next high-impact question only if needed.

## Output Shape

```markdown
## Question

## Why this matters

## What changes depending on your answer
- Option A:
- Option B:

## Conservative default if you want me to proceed
```

When the user asked for implementation and the conservative default is safe, state the default and continue instead of interviewing.
