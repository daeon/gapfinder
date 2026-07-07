---
name: risk-first-implementation-plan
description: Create implementation plans that lead with the decisions most likely to change the architecture, data model, type interfaces, UX flow, or user-facing behavior. Use when the user asks for a plan before coding, wants review of ambiguous design or engineering decisions, or needs an implementation brief for another agent.
---

# Risk First Implementation Plan

Plan around the parts where better information would change the solution. Put mechanical steps last.

## Workflow

1. Inspect the relevant code, tests, docs, and references before planning.
2. Separate decision-heavy work from mechanical work.
3. Apply pre-mortem plus red teaming: describe how the plan could fail, what reviewers might object to, and which hidden constraints could force a pivot.
4. Apply second-order thinking plus systems mapping: show downstream effects across data, APIs, UI, tests, migration, performance, accessibility, and operations.
5. Lead the plan with the decisions the user is most likely to tweak.
6. Include a conservative default for each open decision so implementation can proceed if the user does not answer.

## Plan Structure

Use this order:

1. Goal and success criteria
2. Decisions most likely to need human judgment
3. Proposed defaults and alternatives
4. Architecture or data model impacts
5. Type/interface changes
6. Lifecycle or concurrency behavior
7. User-facing behavior and UX flow
8. Edge cases and failure modes
9. Validation plan
10. Rollback strategy
11. Files likely touched
12. What would invalidate the plan
13. Mechanical implementation steps

For the decision section, prefer this table:

```markdown
| Decision | Default | Alternatives | Why it matters |
|---|---|---|---|
```

When the user asks for an HTML plan or review artifact, make it scannable and lead with the decisions. Do not bury the risky parts under routine refactoring notes.

## Quality Bar

The plan should make it easy for a user or reviewer to say:

- "Yes, proceed with this default."
- "No, change this one decision."
- "This assumption is wrong; here is the missing context."

Avoid vague plan items such as "update the UI" or "add tests." Name the files, contracts, states, and behaviors when known.

## Good Prompts This Skill Should Support

- "Write an implementation plan focused on what I might tweak."
- "Lead with data model changes and UX decisions."
- "Make a plan another agent can implement."
- "Before coding, red-team the plan and name conservative defaults."
