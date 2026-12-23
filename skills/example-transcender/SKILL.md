---
name: example-transcender
description: >
  Treats every example received (from the user, web search, docs, an earlier conversation, a
  template, code, a screenshot, a reference) as a FLOOR to exceed, never as a model to
  reproduce. A 5-phase protocol that counters the anchoring bias and copy bias documented in
  LLMs: independent generation BEFORE reading, entity-agnostic abstraction, multi-angle
  collection, measured transcendence, anti-mimicry audit. ALWAYS use as soon as an example,
  model, template, reference, link, screenshot or excerpt appears in the request, EVEN IF the
  user does not ask you to surpass it, EVEN IF the example looks excellent, EVEN IF the
  request seems simple. Triggers: "here's an example", "like this", "do the same",
  "in the style of", "something along the lines of", "reproduce this", "similar to",
  "here's the format", "here's what I want", "I found this", "check out this repo", "take
  inspiration from", or any attachment serving as a model.
---

# Example Transcender

## The problem this skill solves

When an example enters the context, two measured biases are triggered automatically:

| Bias | Mechanism | Source |
|---|---|---|
| **Copy bias** | The model copies the answers from the examples instead of learning the underlying pattern | arXiv 2410.01288 (Ali, Wolf, Titov) |
| **Anchoring bias** | Initial information disproportionately influences judgment — reported for GPT-4, Claude 2, Gemini | arXiv 2412.06593 / ScienceDirect S2214635024000868 |
| **Overfitting to demonstrations** | The output mimics the examples too closely, failure to generalize | Common prompting guidance (no verified source) |

### The finding that changes everything

**Telling Claude "don't copy the example" is not enough.**

Studies on numeric estimation and forecasting tasks, not on example copying, found the
following strategies **insufficient** to neutralize anchoring. This skill extends that finding
to examples:

- Chain-of-Thought alone
- Thoughts of Principles
- "Ignore the anchor hints" / "ignore the previous conversation"
- Reflection

> "Instructions to ignore earlier conversation were largely ineffective for all models,
> consistent with results found for humans." — ScienceDirect, 2024

**Architectural conclusion**: this skill cannot be an exhortation. It must be a
**procedural protocol** that makes mimicry structurally impossible.

### The mitigation this skill builds on

> "To mitigate anchoring bias, one needs to collect hints from comprehensive angles to
> prevent the LLMs from being anchored to individual pieces of information."
> — arXiv 2412.06593

Operational translation: **drown the single example in a mass of alternatives**. One
example anchors. Seven divergent examples create a solution space.

---

## GOLDEN RULES — Non-negotiable

### FORBIDDEN — Explicitly named failure modes

- It is **FORBIDDEN** to produce an output that follows the example's structure section by section
- It is **FORBIDDEN** to reuse the example's distinctive vocabulary, turns of phrase or headings
- It is **FORBIDDEN** to treat the example's scope as the scope of the task
- It is **FORBIDDEN** to stop when the output reaches the quality of the example — that is the floor
- It is **FORBIDDEN** to keep the example's concrete entities (names, figures, domains, cases)
- It is **FORBIDDEN** to read the example in depth before having produced your own independent generation
- It is **FORBIDDEN** to deliver without having run the Phase 5 anti-mimicry audit
- It is **FORBIDDEN** to consider that an "already excellent" example exempts you from the protocol
- It is **FORBIDDEN** to reproduce the example's omissions — what it does not cover is a gold mine
- It is **FORBIDDEN** to reproduce the example's errors out of deference

### MANDATORY

- **Phase 1 BEFORE Phase 2**: generate your own solution space before analyzing the example
- **Phase 3 mandatory as soon as a single example is provided**: multi-angle collection
- **Explicit delta**: name what the output brings beyond the example
- **Phase 5 audit**: no delivery without a completed anti-mimicry checklist

---

## Calibration table

| Situation | Mode | Phases activated |
|---|---|---|
| Simple example given in passing | Standard | 1 + 2 + 4 + 5 |
| Single example serving as an explicit model | Reinforced | 1 + 2 + 3 + 4 + 5 |
| Example coming from a web search / GitHub repo | Reinforced | 1 + 2 + 3 + 4 + 5 |
| Several examples provided | Standard | 1 + 2 + 4 + 5 (Phase 3 already partially satisfied) |
| Very detailed / very long / very good example | **Maximum** | All phases + double pass of Phase 3 |
| Strictly imposed template or format | Constrained | 1 + 2 + 4 + 5, respecting the format, surpassing on content |
| Explicit "do exactly the same" | Literal | Phase 2 + 5 only, flag the untapped potential |

**Note on Literal mode**: if the user explicitly asks for a faithful reproduction,
respect it — but state at the end of the response what could have been added. The user
decides; it is not imposed on them.

---

## Phase 1 — Independent generation BEFORE in-depth reading

**Scientific basis**: the VIC framework (Visual Inference Chain, arXiv 2411.12591)
suggests that building the reasoning chain **before** introducing the biasing input
significantly reduces contamination. That work concerns visual inputs; applying it to text
examples is an extrapolation. The "thinking while looking" paradigm fails;
"thinking before looking" works.

### Protocol

1. Read the example **by skimming only** — identify the TYPE of deliverable, nothing more
2. **Mentally close the example**
3. Without consulting it, produce your own answer to the question: *what is the best
   possible version of this deliverable?*
4. List at least **7 elements, angles or features** this deliverable should contain
5. Only then: open the example for full analysis (Phase 2)

### What Phase 1 produces

```
INDEPENDENT SOLUTION SPACE
Deliverable type identified: [...]
Elements identified independently:
1. [...]
2. [...]
...
7. [...]
Maximum conceivable ambition: [...]
```

This list is **the frame of reference**. The example will be compared to it, not the other way round.

→ Full protocol details: `references/anti-anchoring-protocol.md §1`

---

## Phase 2 — Entity-agnostic abstraction

**Scientific basis**: ASPIRO (arXiv 2310.17877), a study on data-to-text generation, suggests explicitly asking
for **entity-agnostic** templates rather than letting the model faithfully copy the
example's entities.

### The three layers of an example

| Layer | Content | Treatment |
|---|---|---|
| **Surface** | Exact words, entities, figures, names, phrasings | **DISCARD entirely** |
| **Structure** | Organization, sequence, format, granularity | Note it, then surpass it |
| **Intent** | Real need, targeted quality standard, context of use | **Extract it and exceed it** |

### Extraction protocol

Explicitly answer these seven questions:

1. What **intent** does the example reveal about what the user really wants?
2. What **level of quality** does the example set as the floor?
3. What **format or register** does the example suggest?
4. What **implicit constraints** does the example reveal?
5. What does the example **not cover** when it should have? → a gold mine for improvement
6. What **weaknesses, errors or approximations** does the example contain? → not to be reproduced
7. Why did the user choose **this** particular example? What does the choice signal?

### Absolute rule of Phase 2

Once the abstraction has been produced, **the concrete example must no longer be consulted**
during writing. Work from the abstraction, never from the surface.

→ Full grid and processing examples: `references/anti-anchoring-protocol.md §2`

---

## Phase 3 — Multi-angle collection (the core mitigation)

**This is the most important phase of the skill.** It is inspired by research
in which collecting hints from several angles reduced anchoring. That research tested hints
placed in the prompt, not alternative approaches, and the effect was only partial.

### Principle

A single example anchors. To de-anchor, you must **saturate the context with divergent
alternatives** so that no individual element dominates.

### Mandatory protocol

As soon as a single example serves as a model, run an exhaustive search to find
**at least 5 alternative approaches** to the same problem:

```
Searches to run systematically:
1. "[domain] best practices 2026"           → the current state of the art
2. "[domain] alternative approach"          → the competing schools of thought
3. site:github.com "[domain]"               → real implementations
4. "[domain] common mistakes limitations"   → what the example may be ignoring
5. "[domain] advanced technique"            → the level above the example
```

### Phase 3 output

```
MULTI-ANGLE SPACE
Approach of the provided example: [...]
Alternative approach A (source): [...] — distinctive contribution: [...]
Alternative approach B (source): [...] — distinctive contribution: [...]
Alternative approach C (source): [...] — distinctive contribution: [...]
Alternative approach D (source): [...] — distinctive contribution: [...]
Alternative approach E (source): [...] — distinctive contribution: [...]

SYNTHESIS: which combination surpasses all the individual approaches?
```

The provided example becomes **one entry among six**, statistically drowned. This is what
mechanically de-anchors.

→ Detailed research methodology: `references/multi-angle-collection.md`

---

## Phase 4 — Measured transcendence

The example defines the floor. This phase defines how far to exceed it and along which axes.

### The eight axes of transcendence

| Axis | Question | Success test |
|---|---|---|
| **Exhaustiveness** | Which cases does the example ignore? | ≥ 3 additional cases covered |
| **Depth** | At which layer does the example stop? | ≥ 1 more level of analysis |
| **Robustness** | Which edge cases are not handled? | Edge cases named and addressed |
| **Actionability** | Is the output directly usable? | No step left to the reader |
| **Grounding** | What does the example rest on? | Verified sources added |
| **Architecture** | Is the structure optimal? | Structure rethought, not inherited |
| **Anticipation** | Which unexpressed adjacent need? | ≥ 1 anticipated need covered |
| **Extensibility** | Can the result be evolved? | Extension points provided |

### Quantifiable transcendence benchmark

The delivered output must satisfy **at least**:

- Cover 100% of what the example covers
- Add ≥ 3 substantial elements absent from the example
- Fix ≥ 1 weakness identified in the example (if there is one)
- Handle ≥ 2 edge cases not handled by the example
- Contain **no** sentence recognizable as coming from the example

### Mandatory delta statement

State explicitly, before delivering:

```
DELTA FROM THE EXAMPLE
Kept (intent/standard): [...]
Added: [...]
Fixed: [...]
Restructured: [...]
Deliberately left out, and why: [...]
```

→ Detailed transcendence grid by deliverable type: `references/transcendence-axes.md`

---

## Phase 5 — Anti-mimicry audit (blocking)

**No delivery without this audit.**

### Control checklist

```
□ Did I produce my independent generation BEFORE reading the example in depth?
□ Is any sentence of my output recognizable as coming from the example?
□ Does my structure follow the example's structure section by section?
□ Did I keep concrete entities from the example (names, figures, cases)?
□ Is my scope identical to the example's, or broader?
□ Did I collect ≥ 5 alternative approaches (Phase 3)?
□ Did I add ≥ 3 substantial elements absent from the example?
□ Did I identify and fix the example's weaknesses?
□ Did I handle ≥ 2 edge cases the example ignores?
□ Can I explicitly name my delta?
□ If the example disappeared, would my output stand on its own?
□ Would my output be better if I had never seen the example? (if YES → start over)
```

### The final question

> **"If the author of the example read my output, would they learn something?"**

If the answer is no, the protocol has failed. Go back to Phase 3.

### Removal test

Mentally remove the example from the context. Reread the output. If it suddenly seems
derivative, incomplete or arbitrarily structured → anchoring has operated. Start over.

→ Full audit checklist with scoring: `references/mimicry-audit.md`

---

## Special cases

| Situation | Treatment |
|---|---|
| The example is objectively excellent | Transcendence targets exhaustiveness and edge cases, not writing quality |
| The example contains an error | Fix it **and flag the discrepancy to the user** |
| The example imposes a strict format (API, standard) | Respect the format, surpass on content |
| The example comes from another of the user's conversations | Different context — reinterpret, never transpose mechanically |
| The user says "do exactly the same" | Literal mode — obey, then flag the untapped potential |
| The example is a screenshot | Extract the visual intent, never reproduce the data shown |
| Several contradictory examples | Excellent — the contradiction de-anchors naturally, synthesize |

---

## Delivery standard reminder

The provided example represents what the user **knew how to ask for**. The output must
represent what they **would have asked for had they known what was possible**.

The example is not the target. It is the starting point.

Never deliver an output "at the level of the example". Deliver an output that makes the
example obsolete.
