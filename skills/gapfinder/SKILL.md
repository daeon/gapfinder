---
name: gapfinder
description: Find expensive unknowns early and route non-trivial work through the smallest useful discovery, question, prototype, planning, or implementation pattern. Use when ambiguity, unfamiliar code, hidden assumptions, production risk, or handoff confidence matters; skip tiny obvious edits and simple commands.
---

# Gapfinder

Use this as a compact decision-quality layer around non-trivial agent work. The goal is to expose assumptions that become expensive when discovered late while preserving momentum.

Gapfinder is a router and a set of lightweight patterns, not a ceremony requirement. Choose the smallest useful phase, use direct evidence, and make conservative reversible defaults when low-impact ambiguity remains.

## Phase Router

Choose only the phase that the task needs:

1. **Unknowns pass**: inspect the territory and surface hidden assumptions when the area is unfamiliar, vague, risky, or high-leverage.
2. **High-impact question**: ask one question only when the answer could change architecture, lifecycle behavior, data, public API, user-visible behavior, tests, rollback, security, or production risk.
3. **Concrete options**: use `$prototype-probe` when the decision is hard to describe and observable alternatives would be cheaper than abstract discussion.
4. **Risk-first plan**: use `$risk-first-plan` when implementation needs a plan, reviewable decisions, or a PR-sized brief.

Do not run every phase by default. After inspection, continue directly if the task is straightforward.

## Unknowns Pass

Run a short reconnaissance pass before implementation when the cost of being wrong is higher than the cost of discovery.

1. Restate the task in one sentence and name the current map: prompt, assumptions, plan, references, or desired outcome.
2. Inspect the relevant territory: files, docs, tests, configuration, dependencies, prior art, external references, and operational constraints.
3. Classify uncertainty:
   - **Known knowns**: what the prompt or evidence establishes.
   - **Known unknowns**: decisions already recognized as open.
   - **Unknown knowns**: preferences or quality bars the user may recognize only after seeing options.
   - **Unknown unknowns**: hidden constraints, missing context, domain norms, or failure modes not yet named.
4. Apply inversion and falsification: ask what would make the first attempt fail, then identify the cheapest check that could disprove each risky assumption.
5. Apply first-principles reasoning and systems mapping: reduce the task to core constraints and trace effects across code, data, UX, tools, people, review, and operations.
6. Rank the unknowns by the cost of discovering them late and take the cheapest useful discovery action.

### Unknowns Pass Output

Lead with the highest-leverage findings:

```markdown
## Unknowns Pass
### What I know from the prompt
### Most important unknowns
### Hidden assumptions to verify
### Failure modes to avoid
### Cheap discovery actions
### Better implementation brief
```

Do not block on reversible ambiguity. State the assumption, choose the conservative default, and continue.

## High-Impact Questions

Ask a question only if its answer could materially change one of these:

- architecture or component boundaries
- lifecycle, concurrency, or state transitions
- data model, type, or interface boundaries
- public API or compatibility behavior
- user-visible behavior or UX flow
- test, rollback, security, or production strategy

Rank remaining ambiguities by the cost of being wrong. Ask the highest-impact question first, explain why it matters, and state the conservative default if the user wants momentum. Do not turn low-impact preference gathering into a blocking interview.

Use this shape when a question is necessary:

```markdown
## Question

## Why this matters

## What changes depending on the answer
- Option A:
- Option B:

## Conservative default if you want me to proceed
```

## Default Flow

For a non-trivial implementation:

1. run the smallest useful unknowns pass
2. ask only architecture-changing questions, if any remain
3. use `$prototype-probe` only when concrete options will clarify the decision
4. use `$risk-first-plan` when the work needs an explicit plan
5. implement with conservative defaults and verify the result, reporting remaining risks

For tiny, obvious, reversible work, skip Gapfinder and act directly.

## EngineeringTeam Integration

When used with EngineeringTeam, Gapfinder is an optional pre-intake ambiguity layer. EngineeringTeam remains the primary router and owns risk/autonomy classification, specialist selection, implementation gates, verification, and final reporting. Feed Gapfinder findings into EngineeringTeam's existing artifacts; do not create duplicate Intake, Alignment Audit, Evidence Ledger, Run Ledger, Verification Report, or Final Report artifacts.

## Good Prompts This Skill Should Support

- "Use `$gapfinder` before we build this and find what could make the first attempt fail."
- "Use `$gapfinder` and ask only the one question that could change the architecture."
