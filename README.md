# Gapfinder Agent Skills

Gapfinder is a lean Codex skill pack for finding assumptions that become expensive when discovered late. It routes non-trivial work through the smallest useful discovery, question, prototype, planning, implementation, or review pattern without turning routine edits into ceremony.

## What Is Here

- `skills/` is the only canonical install-ready directory.
- `skills/gapfinder` contains the consolidated workflow and its inline patterns.
- `skills/risk-first-plan` is the dedicated decision-first planning skill.
- `skills/prototype-probe` is the optional concrete-options skill.
- `docs/sample-prompts.md` contains copy-ready prompts.
- `docs/usage-playbook.md` explains how the three skills work together.
- `docs/package-review.md` records the consolidation and migration decisions.
- The ZIP files are historical source archives only; do not install them alongside the current folders.

## Skill Flow

```mermaid
flowchart LR
    A["$gapfinder"] --> B{"Smallest useful phase"}
    B --> C["Inline unknowns pass"]
    B --> D["Inline high-impact question"]
    B --> E["$prototype-probe"]
    B --> F["$risk-first-plan"]
    F --> G["Optional implementation notes"]
    G --> H["Inline merge-readiness explainer"]
```

## Canonical Skills

| Skill | Use When |
|---|---|
| `$gapfinder` | You need the smallest useful discovery phase, implementation notes, or merge-readiness explanation. |
| `$risk-first-plan` | You need a plan led by decisions likely to change the architecture, data, interfaces, UX, or behavior. |
| `$prototype-probe` | You need concrete options, references, mockups, or disposable prototypes before implementation. |

The blindspot pass, architecture-question filter, implementation-notes pattern, and change explainer are intentionally consolidated into `$gapfinder`; they are not separate installable skills.

## Fast Start

For most non-trivial work:

```text
Use $gapfinder.
Route this through the smallest useful phase. Find what could make the first attempt fail, ask only architecture-changing questions, and proceed with conservative defaults.
Task: ...
```

For a decision-heavy implementation:

```text
Use $gapfinder, then $risk-first-plan if the work needs an explicit plan.
Record only material deviations during implementation and finish with behavior preserved, behavior changed, verification, and remaining risk.
Task: ...
```

For concrete alternatives:

```text
Use $prototype-probe before wiring the production behavior.
Create several meaningfully different options and explain what each optimizes for.
Task: ...
```

## Installation

Copy only the three skill folders into your Codex skills directory:

```powershell
Copy-Item -Recurse -Force .\skills\gapfinder, .\skills\risk-first-plan, .\skills\prototype-probe C:\Users\Damon\.codex\skills
```

Do not copy `skills/README.md`, `docs/`, or the ZIP archives as skills. Restart or open a new Codex session so skill discovery refreshes.

When upgrading an older phase-split install, remove the retired standalone phase folders before restarting; the consolidated skill replaces them.

## EngineeringTeam Integration

Gapfinder can be used as an optional pre-intake ambiguity layer. EngineeringTeam remains the primary router and owns risk/autonomy classification, specialist selection, implementation gates, verification, and final reporting. Feed Gapfinder findings into EngineeringTeam's existing artifacts; do not create duplicate Intake, Alignment Audit, Evidence Ledger, Run Ledger, Verification Report, or Final Report artifacts.
