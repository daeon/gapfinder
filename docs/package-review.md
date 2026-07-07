# Imported Package Review

This notes what was taken from `unknowns-first-skills-install-ready.zip` and folded into the unified `skills/` directory.

## Strong Ideas To Keep

### Orchestrator Skill

The imported `unknowns-first` skill has a useful phase router:

1. Blindspot pass
2. Architecture-changing questions
3. References
4. Tweakable plan
5. Implementation notes
6. Merge-readiness review

This is now represented by `skills/unknowns-first`, with narrower triggers so routine tasks do not become heavy.

### Architecture Interview

The imported package had a standalone `architecture-interview` skill. This is now represented by `skills/architecture-interview` because it gives a clean rule:

Ask only questions where the answer could change architecture, lifecycle, data model, public API, customer-visible behavior, rollback, tests, security, or production risk.

### Tweakable Plan

The phrase "decisions most likely to need your judgment" is stronger than generic planning language. Keep the decision table:

| Decision | Default | Alternatives | Why it matters |
|---|---|---|---|

### Merge Readiness

The imported package separates:

- Behavior preserved
- Behavior changed
- Risky paths touched
- Tests missing
- Rollback plan

That structure was folded into `skills/change-explainer-quiz`.

### Implementation Notes

Keep these sections:

- Tests skipped and why
- Human judgment needed
- Follow-up risks

They preserve the most useful context for future attempts.
These sections were folded into `skills/implementation-notes-log`.

## Issues To Avoid

- Do not trigger an umbrella skill on every `implement`, `fix`, or `debug` prompt.
- Do not make agents ask for approval before routine edits when the user asked for implementation.
- Do not maintain separate generated and imported-review folders as competing install tracks.
- Do not put broad README-style documentation inside individual skill folders unless packaging for humans explicitly requires it.

## Current Canonical Directory

Use `skills/` as the only install-ready directory.
