# Anti-anchoring protocol — Foundations and detailed execution

## §0 — Why naive approaches fail

### What was tested and judged insufficient

The following table summarizes the mitigation strategies tested experimentally against
anchoring bias, with their verdict.

| Strategy tested | Typical wording | Experimental verdict |
|---|---|---|
| Chain-of-Thought | "Think step by step" | Insufficient on its own |
| Thoughts of Principles | "State the principles before reasoning" | Insufficient |
| Ignoring Anchor Hints | "Ignore the previous example" | **Largely ineffective** |
| Reflection | "Reread your answer and correct the biases" | Insufficient |
| Multi-angle collection | Saturate the context with alternatives | **Helped in part** (tested as opposing hints) |

Sources: arXiv 2412.06593 (comparative experimental study), ScienceDirect
S2214635024000868 (RCT on GPT-4, Claude 2, Gemini Pro, GPT-3.5).

### The implication for the design of this skill

A skill that merely said "don't copy the example, surpass it" would reproduce exactly the
"Ignoring Anchor Hints" strategy, whose limits have been reported.

That is why this skill is **procedural**: it imposes an order of operations that makes
mimicry structurally difficult, rather than asking for an effort of will.

**Design principle**: do not ask Claude to resist anchoring.
Reorganize the process so that anchoring does not happen.

---

## §1 — Phase 1 in detail: prior independent generation

### Basis

The VIC framework (Visual Inference Chain, arXiv 2411.12591) suggests that the
"thinking while looking" paradigm fails to mitigate input-induced biases, whereas building
the reasoning chain from the textual context **before** introducing the biasing input
significantly reduces contamination.

Transposition: produce your own solution space **before** absorbing the example.

### Step-by-step execution

**Step 1.1 — Classification skim only**

Read the example with a single goal: determine what TYPE of deliverable it is.

```
Possible types: document, code, architecture, analysis, plan, design,
                configuration, workflow, report, presentation, message, other
```

Retain nothing else. Do not memorize any phrasing, structure or figure.

**Step 1.2 — Suspension**

Treat the example as if it no longer existed. Move to the next step without going back to it.

**Step 1.3 — Independent generation**

Answer the question: *what is the best possible version of this type of deliverable,
in this context, without any inherited constraint?*

Produce a list of at least 7 elements. If fewer than 7 come naturally, that is the
signal that anchoring has already operated — start again, deliberately broadening.

**Step 1.4 — Fixing the frame of reference**

This list becomes the frame of reference for comparison. Correct mental framing:

```
CORRECT   : "Does the example cover what I identified?"
INCORRECT : "Did I cover what the example contains?"
```

Reversing the direction of this comparison is the heart of the protocol.

### Phase 1 validation test

Before moving to Phase 2, check:

```
□ Does my list contain ≥ 7 elements?
□ Did I produce this list without consulting the example?
□ Are some of my elements absent from the example? (if none → anchoring likely)
□ Does my ambition go beyond what the example hints at?
```

---

## §2 — Phase 2 in detail: entity-agnostic abstraction

### Basis

ASPIRO (arXiv 2310.17877), a study on data-to-text generation, suggests explicitly asking
the model for **entity-agnostic** templates rather than relying on it not to copy the
entities of the examples provided.

### The three layers — differentiated treatment

#### Surface layer — discard entirely

Contains: exact words, turns of phrase, named entities, figures, application domains,
variable names, section headings, distinctive phrasings, paragraph order.

**Treatment**: complete destruction. No element of this layer may appear in the output,
in any form whatsoever.

Test: if a reader who has seen the example recognizes a phrasing in the output, the
Surface layer has contaminated the result.

#### Structure layer — note, then surpass

Contains: overall organization, logical sequence, granularity, format, information
density, presence of tables/lists/code.

**Treatment**: note it as information about expectations, then **rethink it
independently**. The output's structure must be chosen for its own relevance,
never inherited by default.

Test: is the output's structure the best possible structure, or simply the example's?

#### Intent layer — extract and surpass

Contains: the real need, the targeted quality standard, the context of use, the level of
rigor required, the target audience.

**Treatment**: this is the only layer to keep. It defines the target — which the output
must exceed.

### The seven extraction questions — with answer criteria

| Question | Insufficient answer | Correct answer |
|---|---|---|
| 1. What intent? | "They want a document" | "They want a deliverable a third party can use directly without further explanation" |
| 2. What quality floor? | "It's well done" | "Level: structured, sourced, 3 levels of depth, edge cases missing" |
| 3. What format/register? | "Formal" | "Technical, dense, tables preferred, no narrative" |
| 4. Implicit constraints? | "None" | "Must fit on one screen, must be copyable, must work offline" |
| 5. What does it not cover? | "Nothing in particular" | Explicit list of ≥ 3 identified gaps |
| 6. What weaknesses? | "It's good" | Explicit list, or a reasoned statement that there is no weakness |
| 7. Why this example? | "It's what they had" | "It signals that the table format matters more to them than prose" |

An answer from the "insufficient" column indicates that the extraction was not done
seriously — start again.

### Closing rule

Once the abstraction has been produced, **the concrete example is closed for good**.
Writing is done from the abstraction alone.

If going back to the example proves necessary during writing, it is a sign that the
abstraction was incomplete — complete it rather than consulting the surface.

---

## §3 — Detecting anchoring during production

### Warning signals while writing

| Signal observed | Interpretation | Corrective action |
|---|---|---|
| Urge to reread the example | Incomplete abstraction | Complete the abstraction, do not reread |
| Structure that falls into line naturally | Structural anchoring at work | Deliberately rethink the structure |
| Scope identical to the example's | Framing anchoring | Broaden, starting again from the Phase 1 list |
| Difficulty adding elements | The example has defined what is possible | Return to Phase 3, collect alternatives |
| Feeling that "it's enough" | The example has become the target | The example is the floor, not the target |
| Reuse of the example's vocabulary | Surface contamination | Rephrase entirely |

### The floor test

At any point while writing, ask yourself:

> *Am I aiming to equal the example, or to make it obsolete?*

If the answer is "equal", anchoring has won. Go back to Phase 3.

---

## §4 — The case of the excellent example

The objectively excellent example is the most dangerous case: anchoring is at its maximum
because the deference is justified.

### Specific protocol

1. Explicitly acknowledge the excellence — this does not exempt you from the protocol
2. Transcendence shifts to the axes where even excellence leaves room:
   - **Edge-case exhaustiveness** — an excellent example rarely covers every case
   - **Actionability** — an excellent example may remain theoretical
   - **Grounding** — an excellent example may lack verifiable sources
   - **Extensibility** — an excellent example may be hard to evolve
   - **Anticipation** — an excellent example answers the question asked, not the next ones
3. Never conclude "impossible to do better" without having tested the five axes above

### Wording to avoid at all costs

> "Since the example was already very complete, I followed the same approach."

That sentence is the admission that the protocol has failed.

---

## §5 — The case of an example coming from research

When the example comes from a web search, a GitHub repo or documentation, two biases are
added:

1. **Authority bias** — the published source seems legitimate by nature
2. **Availability bias** — it is the first result found, not the best one

### Mandatory correction

Phase 3 becomes imperative and reinforced: explicitly look for **criticisms** of the
approach found.

```
Mandatory additional searches:
"[approach found] limitations"
"[approach found] vs alternative"
"better than [approach found]"
"[approach found] deprecated OR outdated"
"why not [approach found]"
```

A published approach may be obsolete, contested, or suited to a context different from
the user's. Never adopt it without this check.
