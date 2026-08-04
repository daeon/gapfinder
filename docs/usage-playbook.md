# Usage Playbook

Gapfinder improves judgment without adding ceremony. Use it when the cost of being wrong is higher than the cost of a short discovery pass.

## Skill Selection

| Situation | Skill |
|---|---|
| Non-trivial work, unfamiliar territory, hidden assumptions, or merge-readiness | `$gapfinder` |
| A plan, migration, refactor, public API, data model, or PR-sized brief needs decisions up front | `$risk-first-plan` |
| Visual design, UX flow, architecture style, or behavior is easier to choose from examples | `$prototype-probe` |

The unknowns pass, high-impact-question filter, implementation notes, and completion explainer are patterns inside `$gapfinder`, not standalone commands.

## Standalone Or EngineeringTeam-Integrated

Standalone usage is the default: call `$gapfinder`, `$risk-first-plan`, or the optional `$prototype-probe` directly.

When an agent is using EngineeringTeam, Gapfinder is an optional pre-intake ambiguity layer only. EngineeringTeam still decides the route, risk level, specialist panel, implementation gate, verification strategy, and final report. Feed findings into EngineeringTeam's normal artifacts rather than replacing them or creating parallel artifacts.

## When To Skip

Skip the workflow for tiny, obvious, reversible tasks:

- Fixing a typo
- Running a simple command
- Applying a clearly specified one-line change
- Answering a direct question from already-visible context

For these, act directly.

## Default Operating Mode

When the user asks for implementation, keep moving. Do not turn every ambiguity into a blocking question.

Proceed with conservative defaults unless the ambiguity is:

- Destructive
- Security-sensitive
- Production-impacting
- Architecture-changing
- Irreversible
- In conflict with the user's explicit instruction

Document assumptions afterward.

## Recommended Combinations

### New Feature

1. `$gapfinder` for the smallest useful unknowns pass
2. `$prototype-probe` only if concrete options will clarify the decision
3. `$risk-first-plan` when the work needs an explicit plan
4. Implement with conservative defaults and record material deviations in Gapfinder notes when useful
5. `$gapfinder` merge-readiness explainer

### UI Or Product Ambiguity

1. `$prototype-probe`
2. User reaction or selected direction
3. `$risk-first-plan`
4. Implementation
5. `$gapfinder` merge-readiness explainer

### Debugging Or Incident Follow-Up

1. `$gapfinder` unknowns pass
2. Investigate evidence and falsify risky assumptions
3. `$risk-first-plan` for the fix
4. Implement and record material deviations in Gapfinder notes
5. `$gapfinder` merge-readiness explainer

### Handoff

1. Read existing notes and diffs
2. `$gapfinder` to normalize assumptions, discoveries, and remaining risk
3. `$gapfinder` to package what happened for the next reviewer or session

## Output Quality Bar

A good discovery output should make the next move easier. It should answer:

- What do we know?
- What do we not know?
- What would be expensive to discover late?
- What is the conservative default?
- What evidence would invalidate the plan?
- What should happen next?

## Anti-Patterns

- Loading every phase for every task
- Asking low-impact preference questions
- Creating a long plan for a tiny change
- Treating prototypes as production-ready
- Logging every edit instead of meaningful deviations
- Writing a final explainer without checking tests or changed behavior
