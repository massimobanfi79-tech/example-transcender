# Multi-angle collection — The core mitigation

## §1 — Why this phase is the most important

### The founding experimental result

> "To mitigate anchoring bias, one needs to collect hints from comprehensive
> angles to prevent the LLMs from being anchored to individual pieces of
> information, while simple algorithms such as Chain-of-Thought,
> Thoughts of Principles, Ignoring Anchor Hints, and Reflection are not
> sufficient."
>
> — arXiv 2412.06593, *Anchoring Bias in Large Language Models: An Experimental Study*

### The mechanism

Anchoring works through **relative dominance**: a single element in the context captures
a disproportionate share of the model's attention.

The countermeasure is not to resist that element — it is to **dilute** it until it
represents only a fraction of the available signal.

This is a working illustration, not a measurement:

```
1 example in the context    → relative weight ≈ 100% → total anchoring
6 approaches in the context → relative weight ≈ 17%  → anchoring dissolved
```

### Operational consequence

Phase 3 is not a documentation phase. It is **the de-anchoring mechanism itself**.
Skipping it amounts to running the skill without its active ingredient.

---

## §2 — Collection protocol

### Minimum threshold

**5 alternative approaches minimum.** Below that, the dilution effect is insufficient.

For Maximum mode (very detailed or very good example): **8 approaches minimum**, with a
double research pass.

### The five mandatory query families

#### Family 1 — State of the art

```
"[domain] best practices 2026"
"[domain] state of the art"
"[domain] modern approach"
```

Goal: find out whether the example represents current practice or dated practice.

#### Family 2 — Competing schools

```
"[domain] alternative approach"
"[the example's approach] vs"
"[domain] different methodology"
```

Goal: identify structurally different approaches, not variants.

#### Family 3 — Real implementations

```
site:github.com "[domain]"
"[domain] implementation example production"
"[domain] open source"
```

Goal: see what those who actually built it do, not those who talk about it.

#### Family 4 — Criticisms and limitations

```
"[domain] common mistakes"
"[the example's approach] limitations"
"why not [the example's approach]"
"[domain] pitfalls"
```

Goal: identify what the example ignores or does badly.

#### Family 5 — Higher level

```
"[domain] advanced technique"
"[domain] expert level"
"beyond [the example's approach]"
```

Goal: find what exists above the example's level.

### Additional searches by deliverable type

| Deliverable type | Additional searches |
|---|---|
| Code / architecture | `"[tech] anti-patterns"`, `"[tech] performance"`, `site:github.com awesome-[tech]` |
| Document / report | `"[domain] report structure"`, `"[domain] framework analysis"` |
| Design / interface | `"[domain] design system"`, `"[domain] UX patterns"`, `site:dribbble.com` |
| Analysis / research | `"[domain] methodology"`, `"[domain] peer reviewed"`, `site:arxiv.org` |
| Configuration / system | `"[tool] configuration best practices"`, `"[tool] security hardening"` |
| Workflow / process | `"[domain] workflow optimization"`, `"[domain] automation"` |

---

## §3 — Structuring the output

### Mandatory format of the multi-angle synthesis

```markdown
## MULTI-ANGLE SPACE — [domain]

### Approach provided as an example
Description: [...]
Positioning: [state of the art / standard / dated / context-specific]
Strengths: [...]
Limitations identified: [...]

### Approach A — [name] (source: URL)
Description: [...]
Distinctive contribution vs the example: [...]
Applicable to our case? [yes/no/partially] — why: [...]

### Approach B — [name] (source: URL)
[same structure]

### Approach C — [name] (source: URL)
[same structure]

### Approach D — [name] (source: URL)
[same structure]

### Approach E — [name] (source: URL)
[same structure]

---

## TRANSCENDENCE SYNTHESIS

Elements to keep from the example: [...]
Elements to borrow from the alternatives: [...]
Elements from no source (Phase 1 independent generation): [...]
Chosen combination and rationale: [...]
What this combination brings that no single approach brings: [...]
```

### Synthesis quality criterion

The chosen combination must be **strictly superior to each of the approaches taken in
isolation**, including the provided example.

If the synthesis concludes "the example's approach was the best", there are two cases:

1. The research was insufficient → run it again with different queries
2. It is true → then transcendence targets the Phase 4 axes, not the approach

---

## §4 — When web search is not available

If web search is impossible (offline context, overly specialized domain, internal data),
dilution must be achieved otherwise.

### Substitute 1 — Generating alternatives internally

Produce 5 structurally different approaches to the same problem yourself, before any
writing.

```
Approach 1: [the simplest possible]
Approach 2: [the most exhaustive possible]
Approach 3: [automation-oriented]
Approach 4: [robustness / edge-case oriented]
Approach 5: [a deliberately counter-intuitive approach]
```

The provided example becomes a sixth entry among them.

### Substitute 2 — Multiple professional perspectives

Analyze the problem from five distinct professional points of view:

| Perspective | Question asked |
|---|---|
| Technical expert in the domain | What is technically missing? |
| Non-expert end user | What remains incomprehensible or unusable? |
| Auditor / skeptic | Which claims do not hold up? |
| Security / compliance officer | Which risks are not covered? |
| Maintainer 6 months from now | What is going to break or become obsolete? |

Each perspective produces elements that the example, written from a single perspective,
does not contain.

### Substitute 3 — Cross-conversation search

If the user has worked on adjacent subjects in other conversations, those conversations
are legitimate additional angles. Query them with the available conversation search
tools.

---

## §5 — Common Phase 3 mistakes

| Mistake | Consequence | Correction |
|---|---|---|
| Searching to confirm the example | Reinforces anchoring instead of dissolving it | Explicitly look for contradictions |
| Finding 5 variants of the same approach | No real dilution | Require structurally divergent approaches |
| Reading only the result titles | No substantial contribution | Fetch the main sources |
| Skipping family 4 (criticisms) | Reproduces the example's weaknesses | Family 4 mandatory |
| Collecting, then ignoring it in the writing | Decorative phase | The synthesis must drive the writing |
| Stopping at 2-3 sources, "that's enough" | Dilution threshold not reached | 5 minimum, no exceptions |

### The Phase 3 test

> *If I remove the provided example from my synthesis, do I still have enough material to
> produce an excellent deliverable?*

If not, the collection is insufficient.
