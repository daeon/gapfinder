# Sample Prompts

Use these prompts as copy-ready starting points. Replace the task details and keep only the constraints that matter.

## Unified Flow

```text
Use $unknowns-first.
Route this through the smallest useful unknowns-first workflow. Do not run every phase if the task is simple after inspection.
Task: ...
```

```text
Use $unknowns-first for this non-trivial implementation.
Start with the cheapest useful blindspot pass, ask only architecture-changing questions, then plan and implement with conservative defaults.
Task: ...
```

## Blindspot Pass

```text
Use $unknowns-blindspot-pass before implementation.
Task: Add ...
Context: I am unfamiliar with this area of the repo.
Focus on unknown unknowns, existing patterns, tests, runtime constraints, and what would make the first implementation fail.
End with a better implementation prompt.
```

```text
Use $unknowns-blindspot-pass.
I do not know what questions to ask yet. Inspect the relevant code, docs, tests, and config, then classify known knowns, known unknowns, unknown knowns, and unknown unknowns.
Do not edit files yet.
```

## Architecture Interview

```text
Use $architecture-interview.
Ask the one highest-impact question whose answer could change architecture, lifecycle, data model, public API, tests, rollback, security, or production risk.
Explain why it matters and what changes depending on my answer.
```

```text
Use $architecture-interview only if needed.
If remaining ambiguity is reversible and low-impact, state the conservative default and continue.
Task: ...
```

## Prototype And Reference Probe

```text
Use $prototype-reference-probe.
I know I will recognize the right direction when I see it. Create four meaningfully different options with fake data before wiring anything into the app.
For each option, explain what it optimizes for and what would change in production.
```

```text
Use $prototype-reference-probe.
Reference: ...
Read this as implementation evidence, not just inspiration. Extract semantics, states, naming, structure, edge cases, and quality bars before proposing our version.
```

## Risk-First Plan

```text
Use $risk-first-implementation-plan.
Write a plan that leads with decisions most likely to need my judgment.
Include proposed defaults, alternatives, data model/interface changes, user-visible behavior, tests, rollback, and invalidating discoveries.
```

```text
Use $risk-first-implementation-plan for this PR-sized change.
Proceed only to planning. Put mechanical refactors at the bottom and call out what would force a different approach.
Task: ...
```

## Implementation Notes

```text
Use $implementation-notes-log while you implement this.
If you hit an edge case that forces a deviation, choose the conservative reversible option, log it under Deviations, and keep going.
Also log tests skipped and why, human judgment needed, and follow-up risks.
```

```text
Use $implementation-notes-log to continue this half-finished task.
First read the existing notes, reconcile them with the current repo state, then update the log as you work.
```

## Change Explainer And Quiz

```text
Use $change-explainer-quiz.
Explain what changed, why it changed, behavior preserved, behavior changed, risky paths touched, verification performed, tests missing, rollback plan, and reviewer checklist.
Add a quiz I should be able to pass before merge.
```

```text
Use $change-explainer-quiz to create a Slack-ready handoff.
Lead with the visible outcome, then summarize implementation, tradeoffs, risks, verification, and next steps.
```

## Combined Workflows

```text
Use $unknowns-first, then continue into $risk-first-implementation-plan if the blindspot pass does not find architecture-changing ambiguity.
If the plan is straightforward after inspection, proceed with implementation and use $implementation-notes-log only if you discover meaningful deviations.
```

```text
Use $prototype-reference-probe first, then turn the chosen direction into a $risk-first-implementation-plan.
Do not wire production behavior until the prototype direction is clear.
```

```text
Use $implementation-notes-log during the work and $change-explainer-quiz at the end.
The final answer should include what changed, verification, remaining risk, and what the notes say should be carried forward.
```
