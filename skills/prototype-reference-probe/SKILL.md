---
name: prototype-reference-probe
description: Explore ambiguous requirements through quick prototypes, brainstorms, references, and option sets before committing to implementation. Use when the user knows they will recognize the right direction when they see it; asks for mockups, design directions, prototypes, brainstorms, examples, references, or wants to react before real wiring begins.
---

# Prototype Reference Probe

Use cheap artifacts to expose unknown knowns before they become expensive implementation changes. Prefer observable options over long abstract discussion.

## Workflow

1. Identify the decision that is hard to describe in words: visual taste, interaction feel, workflow shape, architecture style, data model semantics, copy tone, or behavior nuance.
2. Search the territory for existing references: local components, old implementations, tests, docs, vendor code, screenshots, live pages, or examples the user supplied.
3. Build or describe several meaningfully different options. Make differences structural, not cosmetic.
4. Keep prototypes disposable. Use fake data, static HTML, lightweight mocks, sketches, or isolated components when full integration would distort the exploration.
5. Apply design thinking plus scenario planning: show how different users, edge cases, or future constraints change the attractiveness of each option.
6. Ask the user to react to concrete choices when useful, but keep moving if the task asks for execution.

## Reference Mining

When the user points to a reference, read it as implementation evidence, not just inspiration.

Look for:

- Semantics and invariants
- Markup or component structure
- State transitions
- Error and empty states
- Naming and type boundaries
- Visual rhythm, density, and hierarchy

Translate the reference into reusable requirements before coding.

## Output Shape

For brainstorms, produce options ranked by fit, cost, and risk.

For prototypes, include:

- The artifact path or rendered result
- What each option is optimizing for
- What the user should react to
- What would change in the real implementation

Avoid pretending a prototype is production-ready. Name the missing wiring and intentionally fake parts.

## Good Prompts This Skill Should Support

- "Make four different directions so I can react."
- "Mock this before touching the real app."
- "Use this existing module as the behavioral reference."
- "Brainstorm ten intervention points from cheapest to most ambitious."
