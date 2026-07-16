---
name: review-interesting-decisions
description: Review any game, gameplay loop, system, feature, or iteration through the interesting-decisions lens. Use for evaluating meaningful choice, false choices, decision droughts, dominant strategies, decision-time information, player learning, repetition, or before-and-after changes to a game's decision space.
---

# Review Interesting Decisions

## Core principle

Treat player-visible play as a sequence of state-dependent tradeoffs with understandable consequences. A player action is not automatically a decision.

## Required references

Read both before reviewing:

- `references/rubric.md` for evidence rules, decision gates, classifications, diagnostics, and system-level tests.
- `references/report-contract.md` for the required review sections and fields.

## Workflow

1. Select whole-game, focused-loop, or iteration-comparison scope. State the target, decision horizons, and exclusions. Use whole-game scope for broad requests.
2. Gather player-visible evidence. Exercise the running game when useful and available. Inspect implementation or content data when available to verify reachability and causes. Treat design prose as intent only.
3. Map candidate decisions chronologically before judging them. Capture state, goal, options, information, tradeoff, consequences, feedback, and cadence.
4. Apply every structural gate and quality test in the rubric. Classify each beat from evidence rather than intuition.
5. Review cadence, droughts, overload, dominant strategies, cross-horizon effects, premise expression, and truthful learning across the system.
6. Express each improvement as a decision delta: credible alternatives, tradeoff, decision-time information, material consequence, and truthful feedback.
7. Emit the report contract in order. Compare against a prior review only when a real baseline supports the comparison.

## Boundaries

- Label material claims `Observed`, `Implemented-not observed`, or `Intended only`. Give intended-only mechanics no credit in the current-game verdict.
- Use `pass`, `partial`, or `fail` evidence for each test. Never collapse the review into one aggregate score.
- Do not count clicks, rewards, difficulty, content volume, or randomness as interesting by themselves.
- Count expressive, narrative, spatial, social, or informational alternatives only when the game acknowledges them with a relevant tradeoff or material consequence.
- Lower confidence when runtime evidence is unavailable. Do not invent observations.
- Keep findings inside the declared scope. Review only; do not implement changes or create work items unless asked.
