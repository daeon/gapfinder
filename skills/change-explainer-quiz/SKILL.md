---
name: change-explainer-quiz
description: Package completed work into an explainer, reviewer pitch, or comprehension quiz so the user understands what changed before approving or merging. Use after implementation, after a large diff, when the user asks for a report, buy-in document, Slack-ready summary, demo narrative, or quiz about the change.
---

# Change Explainer Quiz

Turn finished work into an understanding artifact. Optimize for reviewer buy-in and user comprehension, not self-congratulation.

## Workflow

1. Inspect the diff, changed files, tests, implementation notes, prototypes, specs, and relevant existing behavior.
2. Explain the change from the reader's starting unknowns: what problem existed, what changed, why this approach, and what risks remain.
3. Apply dialectical method plus pre-mortem: present the strongest reason the change is good, the strongest concern, and how the implementation addresses or leaves that concern.
4. Include evidence: file paths, commands run, screenshots, demo GIFs, test results, or reproduction steps when available.
5. Add a quiz only when the user wants to understand deeply before approval, merge, or handoff.

## Explainer Shape

Use this structure unless the user requests another format:

1. One-sentence outcome
2. What changed
3. Why it changed this way
4. Behavior preserved
5. Behavior changed
6. Important behavior paths
7. Risky paths touched
8. Risks, tradeoffs, and non-goals
9. Verification performed
10. Tests missing
11. Rollback plan
12. Reviewer checklist
13. Quiz

For Slack or approval docs, lead with the demo or visible outcome when available.

## Quiz Rules

Make questions specific enough that passing means the user understands the change.

Prefer:

- Scenario questions
- "What happens when..." behavior checks
- Risk and rollback questions
- File or component responsibility questions

Avoid trivia that only tests memorization of filenames.

Include an answer key after the quiz unless the user explicitly wants to answer first.

## Good Prompts This Skill Should Support

- "Package this into a Slack-ready explainer."
- "Give me a report and quiz so I understand the diff."
- "Help me get reviewer buy-in."
- "Explain what changed, what risks remain, and what I should test."
