---
name: gapfinder
description: Find expensive unknowns early and route non-trivial work through the smallest useful discovery, question, prototype, planning, implementation, or review pattern. Use when ambiguity, unfamiliar code, hidden assumptions, production risk, or handoff confidence matters; skip tiny obvious edits and simple commands.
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
5. **Implementation notes**: keep a lightweight notes section only when the work is long, uncertain, deviates from plan, or needs handoff continuity.
6. **Merge readiness**: finish with a concise explainer that separates behavior changed from behavior preserved, records verification, and names remaining risk. Add a quiz only when the user wants one.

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

## Implementation Notes

Use notes only when they will help a reviewer or another session understand a material discovery. The log is a learning artifact, not a diary. Record:

- deviations from the plan and the evidence that caused them
- edge cases that changed the approach
- conservative defaults and why they were chosen
- constraints found in the codebase or runtime
- meaningful tests, verification, or commands
- follow-ups that should survive context loss

When useful, create or update `implementation-notes.md` unless the user specifies another path. Keep the following compact template:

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

Use an observe-orient-decide-act loop while implementing: compare new evidence to the plan, choose the least risky move, and record what would falsify the choice. Keep implementing unless the discovery makes the task unsafe or impossible.

## Merge Readiness

After implementation, inspect the diff, changed files, tests, notes, prototypes, specifications, and relevant existing behavior. Explain the result from the reader's starting unknowns:

1. one-sentence outcome
2. what changed and why this approach
3. behavior preserved
4. behavior changed
5. important and risky paths touched
6. risks, tradeoffs, and non-goals
7. verification performed
8. tests missing and why
9. rollback plan
10. reviewer checklist
11. optional scenario quiz, only when requested

Use dialectical reasoning and a pre-mortem: state the strongest case for the change, the strongest concern, and how the implementation addresses or leaves that concern. Do not claim verification that was not performed.

## Default Flow

For a non-trivial implementation:

1. run the smallest useful unknowns pass
2. ask only architecture-changing questions, if any remain
3. use `$prototype-probe` only when concrete options will clarify the decision
4. use `$risk-first-plan` when the work needs an explicit plan
5. implement with conservative defaults and record material deviations when useful
6. finish with merge-readiness evidence

For tiny, obvious, reversible work, skip Gapfinder and act directly.

## EngineeringTeam Integration

When used with EngineeringTeam, Gapfinder is an optional pre-intake ambiguity layer. EngineeringTeam remains the primary router and owns risk/autonomy classification, specialist selection, implementation gates, verification, and final reporting. Feed Gapfinder findings into EngineeringTeam's existing artifacts; do not create duplicate Intake, Alignment Audit, Evidence Ledger, Run Ledger, Verification Report, or Final Report artifacts.

## Good Prompts This Skill Should Support

- "Use `$gapfinder` before we build this and find what could make the first attempt fail."
- "Use `$gapfinder` and ask only the one question that could change the architecture."
- "Use `$gapfinder` during this uncertain implementation and record only material deviations."
- "Use `$gapfinder` to explain what changed, what stayed the same, and what remains risky."
