# Unknowns-First Agent Skills

This workspace contains one unified Codex skill pack inspired by the "map vs territory" workflow for agentic work. The core idea is simple: before, during, and after implementation, identify the assumptions that would become expensive if discovered late.

## What Is Here

- `skills/` is the canonical install-ready skill directory.
- `docs/sample-prompts.md` contains copy-ready prompts for common workflows.
- `docs/usage-playbook.md` explains how the skills flow together without overloading routine tasks.
- `docs/package-review.md` records what was harvested from the original imported zip package.
- `unknowns-first-skills-install-ready.zip` is the original source package kept for reference.

## Skill Flow

```mermaid
flowchart LR
    A["$unknowns-first"] --> B{"Which phase?"}
    B --> C["$unknowns-blindspot-pass"]
    B --> D["$architecture-interview"]
    B --> E["$prototype-reference-probe"]
    B --> F["$risk-first-implementation-plan"]
    F --> G["$implementation-notes-log"]
    G --> H["$change-explainer-quiz"]
    C --> D
    D --> E
    D --> F
    E --> F
```

## Canonical Skills

| Skill | Use When |
|---|---|
| `$unknowns-first` | You want the workflow routed through the smallest useful phase. |
| `$unknowns-blindspot-pass` | You are starting unfamiliar, ambiguous, risky, or high-leverage work. |
| `$architecture-interview` | A high-impact ambiguity could change architecture, lifecycle, API, tests, rollback, security, or production risk. |
| `$prototype-reference-probe` | You need options, mockups, references, or concrete artifacts before implementation. |
| `$risk-first-implementation-plan` | You want a plan that leads with decisions likely to change. |
| `$implementation-notes-log` | You are coding through uncertainty and need a durable record of deviations. |
| `$change-explainer-quiz` | You finished work and need a reviewer-ready explanation or comprehension check. |

## Fast Start

For most non-trivial work:

```text
Use $unknowns-first.
Task: ...
```

For a new unfamiliar task:

```text
Use $unknowns-blindspot-pass before implementation.
Task: ...
```

For a risky implementation:

```text
Use $risk-first-implementation-plan, then implement with $implementation-notes-log.
Proceed with conservative defaults unless the ambiguity is destructive, security-sensitive, production-impacting, architecture-changing, or irreversible.
Task: ...
```

For review:

```text
Use $change-explainer-quiz to explain the diff, identify behavior changed vs preserved, list verification, and quiz me before merge.
```

## Installation

Copy the skill folders under `skills/` into your Codex skills directory, usually:

```text
C:\Users\Damon\.codex\skills
```

Do not copy `skills/README.md` as a skill. It is just the directory guide.

## Design Notes

The pack is unified under `skills/`, but the skills remain split by phase so each one has a clean trigger. `$unknowns-first` is the orchestrator; the other skills are tactical phase skills.

The original zip and extracted review material were used as source material, not as a second install track.

## EngineeringTeam Integration

Standalone usage is unchanged: install these skills and invoke `$unknowns-first` or a phase skill directly when you want unknowns-first routing.

When used alongside EngineeringTeam, gapfinder should be treated as an optional pre-intake unknowns layer. EngineeringTeam remains the primary router, owns risk/autonomy classification, and keeps its existing artifact system. Gapfinder-style outputs should map into EngineeringTeam artifacts such as Intake, Alignment Audit, Evidence Ledger, Implementation Gate, Run Ledger, Verification Report, and Final Report instead of creating a parallel workflow.
