---
name: unknowns-blindspot-pass
description: Find and explain relevant unknown unknowns before agent work begins. Use when the user is entering an unfamiliar codebase, domain, design space, data set, tool, API, or workflow; asks for a blindspot pass; says they do not know what questions to ask; or needs help prompting an agent before implementation.
---

# Unknowns Blindspot Pass

Run a short discovery pass that narrows the gap between the user's map of the work and the real territory. Treat this as pre-implementation reconnaissance, not implementation.

## Workflow

1. Restate the task in one sentence and name the apparent "map": the prompt, assumptions, existing plan, references, or desired outcome.
2. Inspect the available territory: relevant files, docs, prior art, tests, constraints, external references, or domain norms. Prefer direct evidence over generic advice.
3. Classify the uncertainty:
   - Known knowns: what the user already specified.
   - Known unknowns: decisions the user already knows are open.
   - Unknown knowns: preferences or quality bars the user may recognize only when shown.
   - Unknown unknowns: risks, hidden constraints, missing context, or domain standards the user did not mention.
4. Apply inversion plus falsification: ask what would make the agent's first attempt fail, then identify the cheapest check that could disprove a risky assumption.
5. Apply first-principles plus systems mapping: reduce the task to core constraints, then show how code, UX, data, tools, people, and review paths interact.
6. Produce a concise "blindspot pass" artifact that helps the user prompt better.

## Output Shape

Lead with the highest-leverage unknowns, not a generic checklist.

Include:

- What I know from the prompt
- Most important unknowns
- Hidden assumptions to verify
- Failure modes to avoid
- Cheap discovery actions
- Better next prompt or implementation brief

When the user wants to keep momentum, do not block on questions. Make the most reasonable assumption, label it, and recommend the next action.

## Good Prompts This Skill Should Support

- "Do a blindspot pass before we build this."
- "I know nothing about this module. Find my unknown unknowns."
- "Help me understand what I do not know about this design/task."
- "Search the codebase and tell me what I should know before prompting an implementation agent."
