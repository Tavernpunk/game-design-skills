# Interesting-decision rubric

## Evidence status

Use one status for every decision row and material claim:

| Status | Meaning | Credit in current verdict |
|---|---|---|
| `Observed` | Exercised through a real player-facing surface during this review. | Full, bounded by the exercised state. |
| `Implemented-not observed` | Current implementation or content establishes a reachable mechanic, but it was not exercised. | Qualified; disclose the runtime gap. |
| `Intended only` | Established only by a design document, issue, proposal, roadmap, or other prose. | None; direction only. |

When runtime access is unavailable, continue from current implementation evidence and lower confidence. Never rewrite implemented evidence as observation.

## Candidate decision record

Record before judging:

- state, trigger, player goal, and horizon;
- at least two claimed options;
- information visible when choosing;
- the outcome or model a player could reasonably expect, and how later evidence could revise that expectation;
- opportunity cost or tradeoff;
- immediate and downstream consequences;
- feedback after resolution; and
- recurrence or cadence.

If credible options cannot be named, record the beat as a candidate non-decision rather than omitting it.

## Structural gates

No structural gate may fail for a real decision. A partial remains structurally valid only under the condition below:

| Gate | Pass | Partial | Fail |
|---|---|---|---|
| Agency | At least two options are credible for the current goal, priority, or intended expression. | A second option is situationally plausible but rarely viable or acknowledged. | Forced sequence, acknowledgement, or only one credible action. |
| Tradeoff | Choosing one benefit sacrifices another relevant benefit, resource, timing, position, relationship, expression, or future option. | A cost exists but rarely changes or meaningfully colors the choice. | The player can obtain all relevant benefits or one option dominates freely. |
| Consequence | The choice materially changes mechanics, narrative, world state, relationships, information, current outcome, or future options. | Effects diverge briefly but reconverge with little impact. | Outcomes are equivalent, cosmetic without acknowledged expression, or disconnected from the choice. |

Any structural `fail` produces `Non-decision`. A `partial` may produce `Fragile` only when two credible options and material divergence still exist; otherwise use `Non-decision`.

## Quality tests

Apply all four after the structural gates:

| Test | Pass | Partial | Fail |
|---|---|---|---|
| Contextuality | The preferred option changes with state, priorities, risk, information, or desired expression. | Context matters, but one option wins most relevant states. | A universal or easily memorized answer dominates. |
| Legibility | The player sees enough relevant information to reason before choosing without necessarily knowing the exact result. | Some decisive information is weak, late, ambiguous without purpose, or expensive to recover. | The player must guess which variables matter or cannot understand the choice's terms. |
| Truthful learning | Feedback accurately connects the choice, relevant causal drivers, and outcome. | Feedback is directionally useful but incomplete or confounded. | Feedback hides or misstates causality and teaches the wrong model. |
| Evolution | Repetition changes the problem through state, pressure, combinations, mastery, relationships, or accumulated consequences. | The choice evolves slowly or only at rare thresholds. | Repetition becomes rote execution. |

## Classification

| Verdict | Rule |
|---|---|
| `Strong` | All structural gates and quality tests pass. |
| `Fragile` | Structural validity remains, but at least one gate or test is partial, or one quality test fails. |
| `Non-decision` | Any structural gate fails, or partial agency or consequence leaves no credible divergence. |

Never average results into a scalar. Show the individual judgments and evidence.

## Diagnostic labels

Attach every applicable label without replacing the gate evidence:

| Label | Diagnostic |
|---|---|
| `forced` | Only one credible action exists. |
| `solved` | One option dominates across relevant contexts. |
| `chore` | Execution or upkeep lacks a meaningful tradeoff. |
| `opaque` | Decision-time information is insufficient. |
| `lottery` | Variance overwhelms causal player influence. |
| `toothless` | Options do not materially diverge. |
| `misleading` | Feedback teaches a causal model the game does not use. |
| `oracle` | The result, hidden cause, or correct action is exposed before commitment, eliminating intended inference or risk. |
| `rote` | A valid initial choice stops changing when repeated. |

Randomness is compatible with an interesting decision when the player can understand and choose exposure, mitigation, exploitation, or recovery. Difficulty and number of inputs are not evidence of decision quality.

## System-level tests

After reviewing individual beats, inspect:

- cadence: meaningful decisions per real play sequence and decision droughts;
- overload: clusters of decisions without sufficient information or feedback;
- dominance: one strategy invalidating neighboring options or systems;
- horizon coupling: short-, medium-, and long-horizon choices affecting one another;
- generativity: consequences creating later decisions instead of only rewards;
- premise expression: strong decisions reinforcing the game's intended fantasy, themes, and design pillars; and
- information integrity: player-facing evidence supports the intended reasoning without exposing hidden answers or withholding facts the design expects the player to use.

Apply secrecy or hidden-information expectations only when the game's design depends on inference, uncertainty, discovery, bluffing, or incomplete knowledge. Do not penalize games for exposing deterministic rules or exact player-owned state when that clarity serves the design.

## Truthful-learning trace

For each important beat, trace:

```text
information before choice -> player action -> actual causal resolution -> visible feedback -> model the player is likely to learn
```

Flag missing links, irrelevant variables credited by feedback, outcomes reported before resolution, or surfaces that disagree about authoritative state.
