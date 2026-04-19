# Method Design — v[n]

**IDEA version:** [path to phase_0_ideation/ideas/IDEA.md as of this spec]
**Experiment setup version:** [path to phase_0_ideation/experiment_setup/EXPERIMENT_SETUP.md]
**Round:** [n]
**Date:** [YYYY-MM-DD]

---

## Revision Note

[Round 1 only: omit this section entirely.
Round 2+ only: one paragraph listing each Confirmer finding addressed in this
revision and where in the spec the change lives. Example: "Addressed three
findings from confirmer_report_1.md: (1) Unclear input shape for Module B — now
specified in §Modules/Module B; (2) Missing premise tag on retrieval-order
decision — added to Decision Log entry 4; (3) Conflicting output type for
Module C vs. Data Flow — corrected Module C's declared output to match."]

---

## Overview

[One paragraph. The core insight of the method and the shape of how it achieves
that insight. A reader should be able to state back the method's claim and
high-level operation after reading this paragraph alone.]

---

## Modules

[Each module gets its own subsection. Aim for 3–6 modules unless more is
genuinely required; over-decomposition is premature detail.]

[**Runner module convention.** The LAST module in this section must be a
**Runner / Driver module** whose job is to compose the upstream modules into
an end-to-end experiment that Phase 2 (Small-Scale Verification) can execute.
Its fields are filled like a normal module, with these extra requirements,
which the Runner has because downstream tooling (`run-experiment`, the
Analyst) parses them:

- **Dependencies** names the **minimum-viable slice** explicitly —
  exactly one dataset, exactly one LLM, the method itself, and 1–2 baselines,
  each drawn from `EXPERIMENT_SETUP.md`. Phase 2 is verification, not
  full-coverage; do not enumerate the entire setup matrix here.
- **Outputs** names the **logged metric keys** the Runner emits to stdout /
  logs (e.g., `eval/accuracy`, `eval/f1` — the Analyst will grep for these
  keys, so list them verbatim as they will appear).
- **Operation** describes the **call order** — which module feeds which,
  how the driver loop iterates (e.g., "for each example in Dataset D:
  Module A → Module B → final score"). It may also name an **expected
  runtime class** ("minutes" / "hours" / "days") if estimable; this is a
  hint to `run-experiment` about whether to launch in background. Omit if
  not estimable.

The Runner is a normal module in all other respects: the Confirmer audits
it like any other, the Coder implements it like any other, the Fidelity
Checker audits it like any other. It is distinguished only by its role in
the Data Flow (it is always the terminal node) and by the enriched content
of its three extra-requirement fields.]

### Module [name]

- **Purpose:** [one sentence — what problem this module solves inside the method]
- **Inputs:** [specific — types, shapes, or content roles; not "a representation"]
- **Outputs:** [specific — same standard]
- **Dependencies:** [other modules this module reads from; external resources
  from EXPERIMENT_SETUP.md it consumes]
- **Operation:** [one paragraph — what the module does, at the level of "what
  transformation is applied to the inputs to produce the outputs". No code, no
  pseudocode. If the operation invokes an LLM, name the model and what role it
  plays.]

[Repeat for each module. The LAST module is the Runner — see convention above.]

---

## Data Flow

[A text diagram showing how data moves through the modules end-to-end. Either
ASCII arrows or a numbered list — whichever is clearer for this method. Every
module name from §Modules must appear. Show where external resources enter
(e.g., "Dataset D → Module A") and where the final output exits.]

Example format:

```
raw input (Dataset D)
    │
    ▼
Module A ── D-dim hidden states ──► Module B
                                        │
                                        ▼
                                    Module C ──► final output
```

---

## Claim Trace

[A table mapping each Core Claim in IDEA.md to the module(s) that operationalize
it and the specific measurement that would support or refute it.]

| Core Claim (from IDEA.md) | Module(s) that test it | Specific measurement |
|---------------------------|------------------------|----------------------|
| [verbatim or tightly summarized claim] | [module names] | [what output is measured, compared how — e.g., "final accuracy on Dataset D vs. Baseline B"] |

[Every Core Claim from IDEA.md must appear. If a claim is not yet operationalized,
do not omit it — list it with "Module(s): none yet" and add an entry in Open
Questions.]

---

## Experimental Integration

[A table mapping each resource from EXPERIMENT_SETUP.md to its role in the method.]

| Resource | Category | Used by module(s) | Role |
|----------|----------|-------------------|------|
| [name] | Dataset / Metric / Baseline / LLM / Code | [module names, or "overall evaluation" for system-level items] | [one line on what it is used for here] |

### Deviations

[Any resource the spec uses that is NOT in EXPERIMENT_SETUP.md. Each entry:

- **Resource:** [name]
- **Category:** [Dataset / Metric / Baseline / LLM / Code]
- **Used by:** [module names]
- **Reason for deviation:** [why the audited setup was insufficient]

If no deviations: write "None — the spec uses only audited resources."]

---

## Decision Log

[Every non-trivial design decision, with premise tag. Numbered so the Confirmer
can cite "Decision Log entry N" in findings.]

1. **Decision:** [what was decided]
   **Rationale:** [why]
   **Premise:** [this decision depends on the premise that ...]

2. ...

[Trivial decisions (e.g., standard data-loading choices already implied by the
dataset's Used-by prior work) do not require entries. When in doubt, include.]

---

## Risk Flags

[Decisions from the Decision Log whose premise could realistically fail. For each:]

- **Risk:** [name]
- **Premise at risk:** [the specific premise from the Decision Log, repeated here]
- **Failure mode:** [what would happen if the premise is wrong]
- **Affected module(s):** [which module(s) break or degrade]

[If no risk flags: write "None — no high-risk premises identified at this stage."]

---

## Open Questions

[Anything you could not resolve from IDEA.md and EXPERIMENT_SETUP.md alone.
Explicit, so the Confirmer can decide whether each is a finding or an
acceptable-to-defer question.]

- [question 1]
- [question 2]

[If none: write "None."]
