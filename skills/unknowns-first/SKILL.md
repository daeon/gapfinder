---
name: unknowns-first
description: Route non-trivial agent work through the right unknowns-first phase skill. Use when starting, continuing, planning, implementing, reviewing, or handing off work where ambiguity, unfamiliar code, hidden assumptions, production risk, review confidence, or long-horizon agent behavior matters. Do not use for tiny obvious edits or simple commands.
---

# Unknowns First

Use this as the top-level workflow router. The goal is to find expensive unknowns early while still preserving momentum.

## Phase Router

Choose the smallest useful phase:

1. **Pre-work discovery**: use the blindspot pattern from `$unknowns-blindspot-pass`.
2. **High-impact ambiguity**: use the interview pattern from `$architecture-interview`.
3. **Needs concrete options**: use the prototype/reference pattern from `$prototype-reference-probe`.
4. **Ready to plan**: use the risk-first planning pattern from `$risk-first-implementation-plan`.
5. **During implementation**: use the notes pattern from `$implementation-notes-log`.
6. **After implementation**: use the explainer/quiz pattern from `$change-explainer-quiz`.

Do not run every phase by default. Match the phase to the task and continue.

## Default Flow

For a non-trivial implementation:

1. Run a brief blindspot pass.
2. Ask only architecture-changing questions, if any remain.
3. Produce a risk-first plan with conservative defaults.
4. Implement when the user requested implementation.
5. Keep implementation notes only if the work is long, uncertain, or handoff-prone.
6. Finish with an explainer that separates behavior changed from behavior preserved.

## Momentum Rule

When the user asks for implementation, proceed with conservative defaults unless the ambiguity is destructive, security-sensitive, production-impacting, architecture-changing, irreversible, or in conflict with explicit user instructions.

Document assumptions and deviations instead of stopping for low-impact questions.

## Output Shape

Use this compact structure when running the full loop:

```markdown
## Unknowns Pass
### Known knowns
### Known unknowns
### Unknown knowns
### Unknown unknowns

## Architecture-changing questions
## Suggested references or prototype path
## Tweakable plan
## Implementation notes
## Merge-readiness / explainer
## Next action
```

Omit sections that are not relevant.
