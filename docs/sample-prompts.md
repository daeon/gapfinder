# Sample Prompts

Use these prompts as copy-ready starting points. Replace the task details and keep only the constraints that matter.

## Unified Flow

```text
Use $gapfinder.
Route this through the smallest useful workflow. Do not run every phase if the task is simple after inspection.
Task: ...
```

```text
Use $gapfinder for this non-trivial implementation.
Start with the cheapest useful unknowns pass, ask only architecture-changing questions, then plan and implement with conservative defaults.
Task: ...
```

## Unknowns Pass And High-Impact Questions

```text
Use $gapfinder before implementation.
Task: Add ...
Context: I am unfamiliar with this area of the repo.
Focus on existing patterns, tests, runtime constraints, hidden assumptions, and what would make the first implementation fail. End with a better implementation prompt.
```

```text
Use $gapfinder.
Ask the one highest-impact question whose answer could change architecture, lifecycle, data model, public API, tests, rollback, security, or production risk. If the ambiguity is reversible and low-impact, state the conservative default and continue.
Task: ...
```

## Prototype And Reference Probe

```text
Use $prototype-probe.
I will recognize the right direction when I see it. Create four meaningfully different options with fake data before wiring anything into the app. For each option, explain what it optimizes for and what would change in production.
```

```text
Use $prototype-probe.
Reference: ...
Read this as implementation evidence, not just inspiration. Extract semantics, states, naming, structure, edge cases, and quality bars before proposing our version.
```

## Risk-First Plan

```text
Use $risk-first-plan.
Write a plan that leads with decisions most likely to need my judgment. Include proposed defaults, alternatives, data model/interface changes, user-visible behavior, tests, rollback, and invalidating discoveries.
```

```text
Use $risk-first-plan for this PR-sized change.
Proceed only to planning. Put mechanical refactors at the bottom and call out what would force a different approach.
Task: ...
```

## Implementation And Completion

```text
Use $gapfinder during implementation.
If an edge case forces a deviation, choose the conservative reversible option and record it under Deviations. Also record tests skipped and why, human judgment needed, and follow-up risks. Do not log routine edits.
```

```text
Use $gapfinder for merge readiness.
Explain what changed, why, behavior preserved, behavior changed, risky paths touched, verification performed, tests missing, rollback plan, reviewer checklist, and remaining risk. Add a scenario quiz only if it would help me understand the change before merge.
```

## Combined Workflows

```text
Use $gapfinder, then continue into $risk-first-plan if the unknowns pass finds architecture-changing decisions.
If the plan is straightforward after inspection, proceed with implementation and record notes only for meaningful deviations.
```

```text
Use $prototype-probe first, then turn the chosen direction into a $risk-first-plan.
Do not wire production behavior until the prototype direction is clear.
```
