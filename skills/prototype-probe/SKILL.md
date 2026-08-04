---
name: prototype-probe
description: Explore ambiguous requirements through quick prototypes, brainstorms, references, and option sets before committing to implementation. Use when the user knows they will recognize the right direction when they see it, asks for mockups, design directions, prototypes, brainstorms, examples, references, or wants to react before real wiring begins.
---

# Prototype Probe

Use cheap, observable artifacts to expose unknown preferences and behavior before they become expensive implementation changes. Prefer concrete options over long abstract discussion.

## Workflow

1. Identify the decision that is hard to describe in words: visual taste, interaction feel, workflow shape, architecture style, data semantics, copy tone, or behavior nuance.
2. Search the territory for existing references: local components, old implementations, tests, docs, vendor code, screenshots, live pages, or examples the user supplied.
3. Build or describe several meaningfully different options. Make differences structural, not merely cosmetic.
4. Keep prototypes disposable. Use fake data, static HTML, lightweight mocks, sketches, or isolated components when full integration would distort exploration.
5. Apply design thinking and scenario planning: show how different users, edge cases, or future constraints change the attractiveness of each option.
6. Ask the user to react to concrete choices when useful, but keep moving if the task asks for execution.

## Reference Mining

When the user points to a reference, read it as implementation evidence, not just inspiration. Look for:

- semantics and invariants
- markup or component structure
- state transitions
- error and empty states
- naming and type boundaries
- visual rhythm, density, and hierarchy

Translate the reference into reusable requirements before coding.

## Output Shape

For brainstorms, produce options ranked by fit, cost, and risk.

For prototypes, include:

- the artifact path or rendered result
- what each option is optimizing for
- what the user should react to
- what would change in the real implementation

Avoid pretending a prototype is production-ready. Name the missing wiring and intentionally fake parts.

## Good Prompts This Skill Should Support

- "Use `$prototype-probe` to make four different directions so I can react."
- "Mock this before touching the real app."
- "Use this existing module as the behavioral reference."
- "Brainstorm ten intervention points from cheapest to most ambitious."
