---
name: implementation-notes-log
description: Maintain a temporary implementation notes log while coding to capture deviations, assumptions, edge cases, conservative choices, and follow-up questions. Use during long or uncertain implementation tasks, when executing a plan, when the agent may discover new constraints mid-work, or when another session will need to learn from the attempt.
---

# Implementation Notes Log

Keep a lightweight record of important decisions discovered during implementation. The log is a learning artifact, not a diary.

## Workflow

1. Create or update `implementation-notes.md` unless the user specifies another path or format.
2. Start with the implementation goal, source plan or prompt, and current assumptions.
3. During work, log only material discoveries:
   - Deviations from the plan
   - Edge cases that changed the approach
   - Conservative defaults chosen
   - Constraints found in the codebase
   - Tests, verification, or commands that matter
   - Follow-ups that should survive context loss
4. Apply OODA plus falsification: observe new evidence, orient against the plan, decide the least risky move, act, then log what would disprove the choice.
5. Keep implementing unless the discovery makes the task impossible or unsafe.

## Log Template

```markdown
# Implementation Notes

## Goal

## Current Assumptions

## Original Plan

## Discoveries

## Deviations

| Deviation | Reason | Risk | Follow-up |
|---|---|---|---|

## Edge Cases Found

## Conservative Choices

## Tests Added

## Tests Skipped And Why

## Verification

## Human Judgment Needed

## Follow-ups
```

## Use Judgment

Do not log every file edit or obvious step. Log the things that would help the next attempt, reviewer, or future agent understand why the work changed shape.

If the implementation plan becomes wrong, update the notes before changing direction. Record the evidence that forced the pivot and the new default.

## Good Prompts This Skill Should Support

- "Keep implementation-notes.md while you work."
- "If you deviate from the plan, pick the conservative option and log it."
- "Track assumptions and edge cases during implementation."
- "Leave notes for the next agent."
