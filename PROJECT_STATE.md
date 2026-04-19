# Project State

> **Living document. Do not accumulate history here — that belongs in `_logs/`.
> Every `session-end` overwrites sections 1–8 in full.**

---

## 1. Position

```
Phase:        [0–6] — [phase name]
Active loop:  [none | Loop N — trigger: "..." — round N of N]
Last step:    [the last concrete action completed, one line]
Updated:      [YYYY-MM-DD]
```

---

## 2. Running Experiments

> Check this section FIRST at session-start. If non-empty, run the `check` command before
> doing anything else. Do not launch new experiments while one is already running.

<!-- EMPTY — no experiments currently running -->

<!--
If an experiment is running, replace the comment above with one or more blocks like this.
The exact `check` command depends on your configured execution environment — local,
remote SSH, SLURM, container, etc. The contract is: the command exits 0 when the
sentinel file log_{n}.done exists.

---
Script:    `<invocation command from the Runner's README>`
Launched:  YYYY-MM-DD HH:MM
Log:       `phase_2_verification/results/log_{n}.txt`
Sentinel:  `phase_2_verification/results/log_{n}.done`
Check:     `<execution-environment-specific command that returns truthy when sentinel exists>`
Output:    `phase_2_verification/results/result_{n}.md` (updated on completion)
On finish: Re-enter `run-experiment` in Finalize mode with "finalize run {n}".
---
-->

---

## 3. Pending Agent Work

> Work delegated this session whose output has not yet been acted on.
> Should be empty at a clean session-end. Non-empty means the session ended abruptly.

<!-- EMPTY -->

<!--
Example:

- Agent: Architect
  Produced: `phase_1_design/method_design_v2.md`
  Waiting on: Confirmer loop — not yet started
  Next action: Trigger Confirmer with method_design_v2.md as input
-->

---

## 4. Key Artifacts

> Version-pinned paths to the canonical files for the current phase.
> `session-start` reads these — not the whole phase directory.

| Role | Path | Notes |
|------|------|-------|
| Current idea | — | — |
| Method design | — | — |
| Experiment setup | — | — |
| Active spec | — | — |
| Latest results | — | — |
| Latest analysis | — | — |

<!--
Example (Phase 2):

| Role | Path | Notes |
|------|------|-------|
| Current idea | phase_0_ideation/ideas/idea_v3.md | Passed stress test |
| Method design | phase_1_design/method_design_v2.md | Confirmed by Confirmer |
| Experiment setup | phase_1_design/EXPERIMENT_SETUP.md | Datasets + baselines locked |
| Active spec | phase_2_verification/specs/spec_encoder_v1.md | Handed to Coder |
| Latest results | phase_2_verification/results/result_1.md | Partial — run still active |
| Latest analysis | — | Pending experiment completion |
-->

---

## 5. Open Decisions

> Choices that block forward progress. Each entry must be resolved before the pipeline
> can advance past it. Main Agent resolves these — do not route around them.

<!-- NONE -->

<!--
Example:

- [ ] Loop 2 result: Tester flagged weak novelty on the "dynamic re-ranking" claim.
      Options: (a) return to Refiner with specific gap-proof task, (b) proceed and
      reframe contribution as incremental. Awaiting Main Agent judgment.

- [ ] Experiment setup: Two candidate datasets identified (WebQSP, CWQ). CWQ is larger
      but preprocessing time is ~4h. Proceed with WebQSP only for Phase 2?
-->

---

## 6. Next Steps

> Ordered concrete action queue. `session-start` presents this to the user before acting.
> Do not begin work before confirming this queue is still valid.

1. *(fill in at session-end)*

<!--
Example:

1. Check experiment status (see §2 Running Experiments).
2. Once results are in: call Analyst with result_1.md → produce analysis_1.md.
3. Main Agent evaluates analysis: poor results? → diagnose root cause (Loop 3).
4. If results OK: proceed to Phase 3 — trigger Architect for full framework spec.
-->

---

## 7. This Session

> Written by `session-end`. Lists files created or significantly modified this session
> and what changed. Replaced in full each session — not a cumulative log.

**Session date:** —

| File | Change |
|------|--------|
| — | — |

<!--
Example:

**Session date:** 2026-03-26

| File | Change |
|------|--------|
| phase_0_ideation/ideas/idea_v3.md | Refiner produced v3: added gap-proof for claim 2, removed weak sub-claim on efficiency |
| phase_0_ideation/pressure_tests/pressure_test_1.md | Tester output: 2 major issues flagged (novelty, assumption) |
| phase_0_ideation/literature/scout_report_2.md | Follow-up scout on adversarial retrieval literature |
| PROJECT_STATE.md | Updated to reflect end of Loop 2, round 1 |
-->

---

## 8. Handoff Note

> One paragraph written by `session-end`. Orients the next session without requiring
> it to re-read everything. Should answer: what happened, what's unresolved, what to do first.

*(written at session-end)*
