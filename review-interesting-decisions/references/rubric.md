# Interesting-decision rubric

## Mechanic evidence status

Use one status for every decision row and material claim:

| Status | Meaning | Credit in current verdict |
|---|---|---|
| `Observed` | Exercised through a real player-facing surface during this review. | Full, bounded by the exercised state. |
| `Implemented-not observed` | Current implementation or content establishes a reachable mechanic, but it was not exercised. | Qualified; disclose the runtime gap. |
| `Intended only` | Established only by a design document, issue, proposal, roadmap, or other prose. | None; direction only. |

When runtime access is unavailable, continue from current implementation evidence and lower confidence. Never rewrite implemented evidence as observation.

## Experience evidence status

Judge emotional response separately from mechanic reachability:

| Status | Meaning | Credit in experience judgment |
|---|---|---|
| `Observed response` | A player's response was witnessed or directly reported during play. | Full, bounded by that player and state. |
| `Inferred trigger` | The mechanic was exercised and presents a plausible emotional trigger, but no player response was observed. | Qualified inference only. |
| `Intended effect` | The desired emotion exists only in prose or reviewer interpretation of unexercised implementation. | None; direction only. |

Exercising a surface proves that the mechanic occurred, not that it produced the intended emotion. A reviewer's own response is one bounded observation, not audience proof.

## Candidate decision record

Record before judging:

- state, trigger, player goal, and horizon;
- at least two claimed options;
- information visible when choosing;
- the outcome or model a player could reasonably expect, and how later evidence could revise that expectation;
- opportunity cost or tradeoff;
- immediate and downstream consequences;
- feedback after resolution; and
- recurrence or cadence;
- the human-relevant event and intended emotion;
- how mechanics, fiction, and presentation give the consequence meaning;
- player attention and comprehension cost; and
- whether recurrence varies through a generative system or repeats an authored beat.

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

## Experience contribution

Judge this separately from `Strong`, `Fragile`, or `Non-decision`. A strong decision may be emotionally inert; a non-decision may still contribute anticipation, relief, spectacle, attachment, or reflection.

| Lens | Pass | Partial | Fail |
|---|---|---|---|
| Emotional relevance | The beat creates a salient human-relevant event and a fitting emotional response. | The intended emotion is plausible but weak, generic, or poorly evidenced. | No material emotional contribution is identifiable. |
| Fiction-mechanic bridge | Fiction and presentation give the mechanical event specific meaning without contradicting it. | The wrapper is coherent but does little amplification. | Fiction is detached from or undermines the mechanics. |
| Felt feedback | Feedback makes the consequence immediate and emotionally legible while remaining causally truthful. | Feedback teaches the result but does not make it land, or lands without enough causal clarity. | The consequence is emotionally absent or misleading. |
| Attention efficiency | Emotional and decision-generating yield justify player attention and comprehension burden. | The benefit is real but costly or uneven across skill levels. | Burden overwhelms the experience produced. |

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

- cadence: meaningful decisions per real play sequence and genuine decision droughts;
- emotional pacing: tension, anticipation, release, reflection, and contrast; do not mislabel useful breathing room as a drought;
- overload: clusters of decisions without sufficient information or feedback;
- dominance: one strategy invalidating neighboring options or systems;
- horizon coupling: short-, medium-, and long-horizon choices affecting one another;
- generativity: compact interacting systems producing varied future decisions and stories instead of repeatedly authored choices or rewards;
- elegance: emotional and decision-generating yield relative to player attention, comprehension burden, development effort, and interference with other experiences;
- accessibility and depth: novices can form useful models while experts continue finding changing decisions;
- reward alignment: extrinsic rewards support rather than distort intrinsic, premise-aligned play or create player remorse for choosing optimally;
- multiplayer: players model and counter one another without dominant equilibria, destructive externalities, divergent-goal traps, or unhandled skill gaps;
- narrative aftermath: choices create specific events, relationships, records, or retellable stories;
- premise expression: mechanics, fiction, and presentation reinforce the game's intended fantasy, themes, and design pillars; and
- information integrity: player-facing evidence supports the intended reasoning without exposing hidden answers or withholding facts the design expects the player to use.

Apply secrecy or hidden-information expectations only when the game's design depends on inference, uncertainty, discovery, bluffing, or incomplete knowledge. Do not penalize games for exposing deterministic rules or exact player-owned state when that clarity serves the design.

## Truthful-learning trace

For each important beat, trace:

```text
information before choice -> player action -> actual causal resolution -> visible and felt feedback -> model and emotion the player is likely to carry forward
```

Flag missing links, irrelevant variables credited by feedback, outcomes reported before resolution, or surfaces that disagree about authoritative state.

Also trace important experience beats:

```text
human-relevant event -> fictional framing -> audiovisual or systemic delivery -> observed or inferred player response
```
