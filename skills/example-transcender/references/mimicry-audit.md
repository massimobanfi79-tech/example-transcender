# Anti-mimicry audit — Blocking checklist before delivery

## §1 — Principle of the audit

Anchoring operates silently. An output may look original to its author while being
structurally derived from the example.

This audit is **blocking**: no delivery takes place without having completed it.

It runs in three independent passes, each detecting a different type of contamination.

---

## §2 — Pass 1 — Surface contamination

Detects the reuse of phrasings, entities and vocabulary.

### Checklist

```
□ Could a sentence of my output be found in the example?
□ Did I keep proper nouns, brands, entities from the example?
□ Did I keep figures, values, thresholds from the example?
□ Did I reuse section headings from the example?
□ Did I reuse the example's distinctive vocabulary?
□ Did I reuse variable, function or file names from the example?
□ Would a reader who has seen the example recognize a phrasing?
```

**Verdict**: any box checked = surface contamination. Rephrase the passage concerned
entirely.

### Legitimate exception

Standard technical terms of the field do not constitute contamination. "Hash function"
is not a reuse; "Smith's lightning hash" is one.

Discrimination test: would the term exist in the output if the example had never existed?
If so, it is not contamination.

---

## §3 — Pass 2 — Structural contamination

Detects inherited organization. This is the hardest contamination to perceive.

### Checklist

```
□ Does my output follow the same section order as the example?
□ Does my output have the same number of main parts?
□ Is my granularity modeled on the example's?
□ Is my format (table/list/prose) inherited rather than chosen?
□ Is my length calibrated on the example's?
□ Is my scope identical to the example's?
□ Did I start and finish on the same types of elements?
```

### Independent reconstruction test

The decisive test of this pass:

> *If I were designing the structure of this deliverable now, without having seen the
> example, would I arrive at the same structure?*

- **Yes, and I can justify every choice** → legitimate structure, natural convergence
- **Yes, but I could not justify why** → disguised inheritance, rethink
- **No** → the example drove the structure, rethink

### Correction

If structural contamination is detected: design a complete alternative outline without
consulting the current output, then compare the two outlines on their own merits. Keep
the best one, which may legitimately be the first — but then by choice, not by inheritance.

---

## §4 — Pass 3 — Framing contamination

Detects inherited scope and ambition. This is the costliest contamination: it limits what
the output can be, even before it is written.

### Checklist

```
□ Did the example define what I consider to be "the subject"?
□ Did I exclude elements because the example did not contain them?
□ Did I stop my research once I had covered the example's scope?
□ Did I assume that the example's depth was the expected depth?
□ Did I reproduce an omission of the example without questioning it?
□ Did I judge my output "sufficient" by comparison with the example?
□ Does my Phase 1 list contain elements that I dropped along the way?
```

**Last box**: this is the most reliable detector. If elements identified in Phase 1 have
disappeared from the final output, the example filtered them out.

### Correction

Go back to the Phase 1 list. For each element absent from the final output, decide
explicitly:

- **Included** → add it
- **Left out for a valid reason** → note the reason
- **Left out without a reason** → the example filtered it out, include it

---

## §5 — The two final tests

### Removal test

Mentally remove the example from the context. Reread the output as if the example had
never existed.

| Observation | Diagnosis |
|---|---|
| The output stands on its own, structure justified, scope coherent | Protocol succeeded |
| The output seems arbitrarily structured | Structural contamination |
| The output seems incomplete or narrow | Framing contamination |
| The output seems derivative | Surface contamination |

### Author test

> **"If the author of the example read my output, would they learn something?"**

| Answer | Verdict |
|---|---|
| Yes, several substantial things | Transcendence succeeded |
| Yes, one detail | Marginal transcendence — redo Phase 4 |
| No | **Protocol failure — redo Phase 3** |

This test is the ultimate criterion. An output that would teach the author of the example
nothing has merely reproduced what already existed.

---

## §6 — Consolidated scoring grid

### Calculation

| Pass | Boxes checked | Penalty |
|---|---|---|
| Pass 1 — Surface | ___ / 7 | −2 per box |
| Pass 2 — Structure | ___ / 7 | −3 per box |
| Pass 3 — Framing | ___ / 7 | −4 per box |

**Starting score: 100.**

| Final score | Verdict | Action |
|---|---|---|
| 90-100 | Independent output | Deliver |
| 70-89 | Minor contamination | Fix the checked boxes, then deliver |
| 50-69 | Significant contamination | Go back to Phase 2 |
| < 50 | Derivative output | **Start over at Phase 1** |

### Weighting — rationale

The penalties increase because the contaminations increase in severity:

- **Surface** (−2): visible, fixable by local rephrasing
- **Structure** (−3): invisible, requires reworking the organization
- **Framing** (−4): invisible and limiting, caps the value of the whole output

---

## §7 — Audit log

For important deliverables, record the audit:

```markdown
## ANTI-MIMICRY AUDIT — [deliverable] — [date]

Pass 1 (surface)   : __/7 boxes → penalty __
Pass 2 (structure) : __/7 boxes → penalty __
Pass 3 (framing)   : __/7 boxes → penalty __
SCORE: __/100

Removal test : [stands alone / derivative / incomplete / arbitrary]
Author test  : [would learn what?]

Corrections applied:
- [...]

Final verdict: [delivered / redone from Phase __]
```

---

## §8 — Signals of systemic failure

If audits regularly reveal the same contaminations, the cause lies upstream:

| Recurring contamination | Probable cause | Process correction |
|---|---|---|
| Surface | Example reread during writing | Reinforce the Phase 2 closing rule |
| Structure | Phase 1 botched or skipped | Enforce the 7-element minimum |
| Framing | Phase 3 insufficient | Raise the threshold from 5 to 8 approaches |
| All | Protocol applied only formally | Revisit the foundation in §0 of the protocol |

### The most serious signal

> "Since the example was already very good, there wasn't much to add."

This sentence, in all its forms, signals that the example has become the target instead of
the floor. It invalidates the entire protocol and requires a complete restart.
