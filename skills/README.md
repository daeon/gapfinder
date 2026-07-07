# Skills

This is the canonical install-ready skill directory. Use these folders as the single source of truth.

## Flow

```mermaid
flowchart LR
    A["$unknowns-first"] --> B["$unknowns-blindspot-pass"]
    A --> C["$architecture-interview"]
    A --> D["$prototype-reference-probe"]
    A --> E["$risk-first-implementation-plan"]
    E --> F["$implementation-notes-log"]
    F --> G["$change-explainer-quiz"]
    B --> C
    C --> D
    C --> E
    D --> E
```

## Canonical Skills

| Skill | Role |
|---|---|
| `$unknowns-first` | Orchestrates the smallest useful unknowns-first workflow. |
| `$unknowns-blindspot-pass` | Finds hidden assumptions before work starts. |
| `$architecture-interview` | Asks one high-impact clarification question at a time. |
| `$prototype-reference-probe` | Uses references and prototypes to expose implicit preferences. |
| `$risk-first-implementation-plan` | Leads planning with decisions likely to change. |
| `$implementation-notes-log` | Captures meaningful deviations and discoveries while coding. |
| `$change-explainer-quiz` | Packages completed work for review, handoff, or merge confidence. |

## Install

Copy the folders in this directory, except this `README.md`, into:

```text
C:\Users\Damon\.codex\skills
```

Restart or open a new Codex session so discovery refreshes.
