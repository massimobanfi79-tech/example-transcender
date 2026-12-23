# Axes of transcendence — Grids by deliverable type

## §1 — The eight universal axes

These axes apply to every type of deliverable. Each must be evaluated explicitly.

### Axis 1 — Exhaustiveness

**Question**: which cases, situations, variants does the example ignore?

**Method**: list the cases covered by the example, then systematically enumerate the
adjacent cases not covered.

**Success threshold**: ≥ 3 additional cases handled.

**Trap**: adding trivial cases to reach the count. The added cases must be cases the user
will actually encounter.

### Axis 2 — Depth

**Question**: at which layer of analysis does the example stop?

**Method**: identify the level reached (description → explanation → mechanism → root
cause → systemic implication), then go down at least one level.

**Success threshold**: ≥ 1 additional level of analysis, applied to all the main points
and not just one.

**Trap**: deepening an isolated point to tick the box. Depth must be uniform.

### Axis 3 — Robustness

**Question**: which edge cases, errors, failures are not handled?

**Method**: for each component of the deliverable, ask "what happens if this fails?"

**Success threshold**: ≥ 2 edge cases named and addressed.

**Universal edge cases to check systematically**:

```
□ Empty / missing input
□ Malformed input or unexpected type
□ Abnormally high volume
□ Unavailability of an external dependency
□ Insufficient permissions
□ Interruption during execution
□ Concurrency / simultaneous execution
□ Environment different from the expected one
```

### Axis 4 — Actionability

**Question**: can the recipient use the output without an additional step?

**Method**: simulate real use end to end, spot every place where the reader would have to
look for information elsewhere.

**Success threshold**: zero steps left to the reader.

**Test**: give the output to someone who did not follow the conversation — can they act?

### Axis 5 — Grounding

**Question**: what does the example rest on? Can its claims be verified?

**Method**: identify the example's unsourced claims, verify them, source them or correct
them.

**Success threshold**: every central claim is verifiable or explicitly flagged as
uncertain.

### Axis 6 — Architecture

**Question**: is the example's structure optimal, or merely inherited?

**Method**: design the structure independently, then compare. Keep the example's
structure only if it wins the comparison.

**Success threshold**: the chosen structure can be justified independently of the example.

**Major trap**: this is the axis where anchoring resists the most. Structure gets copied
without anyone noticing.

### Axis 7 — Anticipation

**Question**: which adjacent need has the user not expressed but will run into?

**Method**: project usage over time — what will they want to do right afterwards?

**Success threshold**: ≥ 1 anticipated need covered or flagged.

### Axis 8 — Extensibility

**Question**: can the result be evolved without redoing it?

**Method**: identify likely points of variation, provide extension points.

**Success threshold**: the extension points are named.

---

## §2 — Specific grids by deliverable type

### Code and development

| Specific axis | Check | Threshold |
|---|---|---|
| Error handling | Is every fallible call protected? | 100% |
| Tests | Is the code testable? Are tests provided? | Nominal case + 2 edge cases |
| Performance | Algorithmic complexity identified? | Documented if non-trivial |
| Security | Injections, secrets, permissions, input validation | Complete checklist |
| Dependencies | Versioned? Justified? Alternatives? | All versioned |
| Documentation | Can a third party take over the code? | Interfaces documented |
| Portability | Does it work outside the dev environment? | Paths and env verified |

**Typical ways of surpassing a code example**: adding the missing error handling, edge
cases, typing, tests, interface documentation, and performance notes.

### Document, report, analysis

| Specific axis | Check | Threshold |
|---|---|---|
| Sourcing | Is every central claim sourced? | 100% of central claims |
| Contradictions | Are opposing viewpoints addressed? | ≥ 1 serious counter-argument |
| Granularity | Is the level of detail suited to the reader? | Uniform and justified |
| Synthesis | Is there an explicit verdict? | Verdict + level of certainty |
| Navigability | Can information be found quickly? | Explicit structure |
| Blind spots | Which perspectives are missing? | ≥ 3 perspectives covered |

**Specific trap**: the report that lists surface facts without critical analysis.
Enumeration is not analysis. Every fact must come with its implication.

### Architecture and systems

| Specific axis | Check | Threshold |
|---|---|---|
| Failure modes | What happens if each component goes down? | All components covered |
| Scaling | Does the system hold at 10x? 100x? | Limits identified |
| Observability | Can a problem be diagnosed in production? | Logs + metrics planned |
| Migration | How to move from the existing setup to this architecture? | Path documented |
| Cost | What is the real operating cost? | Order of magnitude given |
| Reversibility | Can we roll back? | Rollback planned |

### Design and interface

| Specific axis | Check | Threshold |
|---|---|---|
| States | Empty, loading, error, success, partial | 5 states covered |
| Accessibility | Contrast, keyboard navigation, screen readers | Standards verified |
| Responsive | Behavior at all sizes | ≥ 3 breakpoints |
| Consistency | Is the visual system systematic? | Tokens defined |
| Interaction | Feedback on every user action | 100% of actions |

### Workflow and automation

| Specific axis | Check | Threshold |
|---|---|---|
| Idempotence | Does rerunning produce the same result? | Verified |
| Resumption | Can it resume after an interruption? | Resume point defined |
| Notification | Does the user know what is happening? | Success and failure notified |
| Cleanup | Are temporary artifacts deleted? | Systematic |
| Triggering | Manual, scheduled, event-driven? | Explicit |

---

## §3 — The delta statement

### Mandatory format

Before delivery, produce this statement — mentally at the very least, explicitly if the
user can benefit from it.

```markdown
## DELTA FROM THE EXAMPLE

**Kept** (intent and quality standard)
- [...]

**Added** (absent from the example)
- [...] → axis: [exhaustiveness/depth/robustness/...]
- [...] → axis: [...]
- [...] → axis: [...]

**Fixed** (weakness or error in the example)
- [...] → reason: [...]

**Restructured** (organization rethought)
- [...] → reason: [...]

**Deliberately left out**
- [...] → reason: [...]
```

### When to present the statement to the user

| Situation | Present it? |
|---|---|
| The example contained an error | **Yes, mandatory** |
| The output visibly departs from the example's format | Yes, briefly |
| The user asked for a faithful reproduction | Yes — flag the untapped potential |
| Standard transcendence with no surprises | No — the delta is visible in the output |

### Wordings to ban from the statement

| To ban | Why |
|---|---|
| "I followed your example" | Admission that the protocol failed |
| "As in the example provided" | Signals anchoring |
| "I used the same structure" | Structure inherited, not chosen |
| "Since the example was complete, I did the same" | Giving up on transcendence |

---

## §4 — Quantifying transcendence

### Self-assessment scale

Assign a score per axis, out of 3:

```
0 = the output adds nothing on this axis compared with the example
1 = marginal improvement
2 = substantial improvement
3 = the example is made obsolete on this axis
```

**Total score out of 24.**

| Score | Verdict | Action |
|---|---|---|
| 20-24 | Clear transcendence | Deliver |
| 14-19 | Adequate transcendence | Deliver, identify the weak axes |
| 8-13 | Insufficient transcendence | Redo the axes scored 0-1 |
| < 8 | Mimicry | **Start over at Phase 1** |

### Per-axis floor rule

No axis may stay at 0 without explicit justification. An axis at 0 means the output adds
nothing on that dimension — this is acceptable only if the axis is out of scope, which
must be stated.
