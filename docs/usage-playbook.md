# Usage Playbook

The unknowns-first workflow is meant to improve judgment, not add ceremony. Use it when the cost of being wrong is higher than the cost of a short discovery pass.

## Skill Selection

| Situation | Skill |
|---|---|
| Non-trivial work and you want routing through the smallest useful phase | `$unknowns-first` |
| New codebase area, vague task, production risk, unfamiliar domain | `$unknowns-blindspot-pass` |
| A question could change architecture, data model, public API, rollback, security, or production risk | `$architecture-interview` |
| Visual design, UX flow, architecture style, "I will know it when I see it" | `$prototype-reference-probe` |
| User asks for a plan, PR-sized change, migration, refactor, public API, data model | `$risk-first-implementation-plan` |
| Long-running work, handoff, discovered edge cases, plan drift | `$implementation-notes-log` |
| Finished work, review, PR, merge confidence, stakeholder explanation | `$change-explainer-quiz` |

## Standalone Or EngineeringTeam-Integrated

Standalone usage remains the default for this pack: call `$unknowns-first` as the orchestrator, or call a tactical phase skill directly.

When an agent is using EngineeringTeam, use these skills as an optional pre-intake ambiguity layer only. EngineeringTeam should still decide the route, risk level, specialist panel, implementation gate, verification strategy, and final report. Unknowns-first findings should feed EngineeringTeam's normal artifacts rather than replacing them.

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

1. `$unknowns-first`
2. `$unknowns-blindspot-pass` if the area is unfamiliar
3. `$architecture-interview` only for high-impact ambiguity
4. `$risk-first-implementation-plan`
5. `$implementation-notes-log` if the work is multi-file or uncertain
6. `$change-explainer-quiz`

### UI Or Product Ambiguity

1. `$prototype-reference-probe`
2. User reaction or selected direction
3. `$risk-first-implementation-plan`
4. Implementation
5. `$change-explainer-quiz`

### Debugging Or Incident Follow-Up

1. `$unknowns-first`
2. `$unknowns-blindspot-pass`
3. Investigate evidence
4. `$risk-first-implementation-plan` for the fix
5. `$implementation-notes-log`
6. `$change-explainer-quiz`

### Handoff

1. Read existing notes and diffs
2. `$implementation-notes-log` to normalize current state
3. `$change-explainer-quiz` to package what happened

## Output Quality Bar

A good unknowns-first output should make the next move easier. It should answer:

- What do we know?
- What do we not know?
- What would be expensive to discover late?
- What is the conservative default?
- What evidence would invalidate the plan?
- What should happen next?

## Anti-Patterns

- Loading every skill for every task
- Asking low-impact preference questions
- Creating a long plan for a tiny change
- Treating prototypes as production-ready
- Logging every edit instead of meaningful deviations
- Writing a final explainer without checking tests or changed behavior
