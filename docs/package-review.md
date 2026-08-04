# Package Review And Consolidation

The pack now has three installable skills. The previous phase split was useful as source material, but it made the normal workflow look larger than it is and encouraged stale cross-skill references.

## Consolidation Map

| Former phase responsibility | Current home |
|---|---|
| top-level routing and unknowns pass | `skills/gapfinder` |
| architecture-changing question filter | `skills/gapfinder` |
| implementation notes and deviation tracking | `skills/gapfinder` |
| merge-readiness explainer and optional quiz | `skills/gapfinder` |
| decision-first implementation planning | `skills/risk-first-plan` |
| prototypes and reference mining | `skills/prototype-probe` |

The consolidated skill preserves the strongest source ideas:

- classify known knowns, known unknowns, unknown knowns, and unknown unknowns
- use inversion and falsification to find cheap checks for risky assumptions
- ask only questions that can change architecture, lifecycle, data, APIs, UX, tests, rollback, security, or production risk
- keep the decision table with defaults, alternatives, and why the decision matters
- record only material implementation deviations, tests skipped, human judgment, and follow-ups
- separate behavior preserved from behavior changed and include evidence, missing tests, and rollback

## Design Decisions

- `$gapfinder` is the default entry point for non-trivial work.
- `$risk-first-plan` remains separate because planning is a distinct, reusable output.
- `$prototype-probe` remains optional because concrete option exploration is a distinct interaction mode.
- The old phase-specific folders are no longer installable and must not be referenced by current prompts or install instructions.
- `skills/` is the only active install-ready directory. The ZIP archives are retained as historical source material, not as a second install track.
- EngineeringTeam integration remains additive: Gapfinder findings feed its existing artifacts instead of creating parallel artifacts.

## Issues To Avoid

- Do not trigger Gapfinder on every tiny edit or simple command.
- Do not make agents ask for approval before routine edits when implementation was requested.
- Do not ask low-impact preference questions when a reversible conservative default is safe.
- Do not treat prototypes as production-ready.
- Do not log every edit instead of meaningful deviations.
- Do not maintain competing install tracks or duplicate EngineeringTeam artifacts.
