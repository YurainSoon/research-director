# Multi-Agent Research Framework — Project Overview

> This file is the canonical introduction to the project. Read it at the start of any new session to avoid re-explaining the framework from scratch.

---

## What This Project Is

A multi-agent system designed to assist the full lifecycle of academic research — from raw idea to submitted paper. The human researcher acts as a high-level director; a **Main Agent** orchestrates all other specialized agents and drives continuous progress. The framework is implemented with Claude Code as the execution environment.

---

## Agent Roster

| Agent | Role |
|---|---|
| **Main Agent** | Central orchestrator. Receives user input, allocates tasks to all other agents, evaluates outputs, and decides loop transitions. |
| **Refiner** | Works with Main Agent and user to iteratively sharpen raw ideas into a precise, well-scoped research proposal. |
| **Tester** (`idea-pressure-tester`) | Adversarially stress-tests the finalized idea to expose weak points, logical gaps, and vulnerabilities. |
| **Architect** (`method-architect`, called "frameworker" in early notes) | Translates the research idea into a concrete, implementable method specification. Works inside a loop with the Confirmer until the spec is ALL CLEAR. |
| **Confirmer** (`spec-confirmer`) | Pre-implementation spec validator. Checks that the Architect's spec is complete, unambiguous, and aligned with IDEA.md and EXPERIMENT_SETUP.md. Returns ALL CLEAR or structured findings. |
| **Coder** (`code-implementer`) | Implements one module at a time from the confirmed spec. Works inside a per-module loop with the Fidelity Checker until ALL CLEAR. Does not execute code. |
| **Code Fidelity Checker** (`code-fidelity-checker`) | Post-implementation code auditor. Verifies that a module's implemented code faithfully matches the confirmed spec's module section. Returns ALL CLEAR or structured findings. Static audit only; does not run code. |
| **Analyst** (`experiment-analyst`) | Reads `result_{n}.md` and produces `analysis_{n}.md` with structured diagnosis per DESIGN_NOTES §9's six categories (code bug / bad setup / method component fails / claim mismatch / feasibility failure / idea invalid) and a dominant rollback depth (Low / Medium / High / Critical). Provides evidence + severity; does not make routing decisions. |
| **Ablation Designer** (`ablation-designer`) | Translates the Story Advisor's falsifiable contribution bullets into a per-variant ablation plan. Reads IDEA + `framework_v{m}.md` + latest `story_check_{k}.md` (primary attribution anchor) + Phase 3 matrix analyses; produces `phase_4_ablation/plans/ablation_plan_v{n}.md` with one variant per usable contribution bullet. Each variant names the component to ablate, the ablation operation (Remove / Replace-with-baseline / Replace-with-simpler), a falsifiable expected outcome vs. a named baseline, entanglement flags, cell scope, carry-forward modules from Phase 3, and priority tier. Hard boundaries: does not write spec deltas, not a coder, not a runner, does not interpret results (Story Advisor Context C handles attribution updates). Per DESIGN_NOTES §10. |
| **Story Advisor** (`story-coherence-advisor`) | Narrative coherence auditor. First invoked after Phase 2 validates claims (Context A — first narrative draft); runs continuously through Phase 3 / Phase 4 (Context B — Phase 3 checkpoint; Context C — Phase 4 ablation integration). Reads IDEA + spec + analyses; produces `story_check_{k}.md` with narrative arc, per-link alignment, fracture diagnosis (method-ahead-of-story vs. story-ahead-of-method), falsifiable contribution bullets, binary verdict (COHERENT / FRACTURED). Not a writer — produces outline, Writer expands later. Per DESIGN_NOTES §4 and §10. |
| **Writer** (`writer`) | Paper-drafting agent for Phase 6. Invoked per-section by the `phase6-writing` skill. Reads IDEA + `framework_v{m}.md` + latest `story_check_{k}.md` + `PHASE_3_SUMMARY.md` + `PHASE_4_SUMMARY.md` + `PHASE_5_SUMMARY.md` + both latest reviewer reports + finalized Phase 2/3/4 analyses as evidence floor + prior section draft (Case B). Produces `phase_6_writing/sections/{section}_v{s}.md` with drafting rubric (Writer-level concerns scoped to this section), section draft with inline `<!-- trace: ... -->` and `<!-- addresses: ... -->` comments, residual notes, revision notes. Two invocation cases: A (fresh section draft), B (revision after Phase 5 Case C / Loop 4 / Story Advisor change). The reviewers' Writer-level framing concerns become the drafting rubric — claim strength, framing, citation, hedging all constrained by them. Hard boundaries: does NOT run experiments, does NOT author new contribution bullets (Story Advisor's job), does NOT dispute Analyst or reviewer verdicts, does NOT rewrite the spec, does NOT draft multiple sections per invocation. |
| **Constructive Reviewer** (`reviewer-constructive`) | Improvement-oriented pre-submission reviewer for Phase 5. Reads IDEA + `framework_v{m}.md` + latest `story_check_{k}.md` + `PHASE_3_SUMMARY.md` + `PHASE_4_SUMMARY.md` + every finalized Phase 2/3/4 analysis + optional paper draft (`phase_6_writing/` if it exists). Produces `phase_5_review/reports/review_constructive_v{n}.md` with strengths, priority-ordered concerns (each with severity Fatal/Major/Minor + one routing hint from a normalized list — Ablation Designer Case B, Architect/Phase 1 Case B, Experimental Setup revisit, Phase 3 Case B rerun, Story Advisor revision, Refiner round, Writer-level framing, Scout/Tester re-invocation), and Overall Recommendation (ready-to-write / minor-revision / major-revision / fundamental-rework). Three invocation contexts: A (fresh), B (post-Loop-4 re-review), C (paper-draft review). Hard boundaries: does not execute experiments, does not design fixes, does not dispute Analyst or Story Advisor verdicts. |
| **Adversarial Reviewer** (`reviewer-adversarial`) | Hostile pre-submission reviewer for Phase 5. Same inputs as Constructive but framing is adversarial — identifies central claim precisely, names the single strongest counter-signal as lead attack, enumerates objections by attack dimension (central claim vs. evidence, baseline weakness, novelty delta, overclaiming, reproducibility) each with severity + routing hint (same normalized list, plus "Unfixable within project scope" for fundamental gaps). Produces `phase_5_review/reports/review_adversarial_v{n}.md` with Summary Verdict ("publishable pending X" / "needs major work on Y" / "fundamental gap on Z" / "unpublishable without re-ideation"). Same three invocation contexts. Hard boundaries: does NOT suggest fixes — adversarial stance only, does not coordinate with Constructive, does not dispute verdicts from Analyst or Story Advisor. |
| **Literature Scout** (`literature-scout`) | Searches for related work to assess novelty and inform the idea. Also serves the Experimental Setup Module's "Audit" context. |
| **Experiment Setup Auditor** (`experiment-setup-auditor`) | Aggregates verified datasets, metrics, baselines, LLMs, and reusable code from existing scout/tester literature; produces `EXPERIMENT_SETUP.md`. |

---

## Pipeline and Loops

The workflow proceeds through phases, with four defined feedback loops.

```
User provides raw idea
        │
        ▼
[Phase 0: Ideation] ──────────────────────────────────────────────┐
  Literature Scout → assess novelty                                │
  Main Agent + Refiner → iterative idea refinement (user can      │
  intervene) → IDEA v1                                            │
  Tester → stress test → weak points                              │
  Main Agent evaluates: major flaw? ──YES──► back to Refiner ◄────┘  (Loop 2)
        │ NO
        ▼
[Experimental Setup Module]  (between Phase 0 and Phase 1; per DESIGN_NOTES §5)
  Experiment Setup Auditor → mines hooks from scout/tester literature →
  verifies dataset/baseline/code accessibility → produces EXPERIMENT_SETUP.md
  Main Agent evaluates exit-check; on thin coverage may invoke Scout (Audit
  context) for supplementary search and re-audit.
        │
        ▼
[Phase 1: Method Design]
  Architect ↔ Confirmer  (direct loop, max 3 rounds; Main Agent only monitors)
     Architect produces initial spec (method_design_v1.md)
     Confirmer reviews → ALL CLEAR or REVISIONS NEEDED
     On REVISIONS: Architect revises → next round
     Loop converges on ALL CLEAR (or user override at round cap)
  Main Agent runs phase1-exit-check on the confirmed spec.
        │
        ▼
[Phase 2: Small-Scale Verification]
  Coder ↔ Fidelity Checker  (per-module direct loop, max 3 rounds per module;
                             outer loop iterates modules in spec-declared order;
                             last module is the Runner / Driver that composes
                             the others into a runnable experiment)
     Coder implements one module from confirmed spec (code/{module}/)
     Fidelity Checker audits code-vs-spec → ALL CLEAR or REVISIONS NEEDED
     On REVISIONS: Coder revises → next round for that module
     Module converges on ALL CLEAR (or user override at per-module round cap),
       then next module
  run-experiment  (Launch mode)
     Smoke-test pre-flight on each module → GPU pre-flight on remote →
     background launch on `ssh <alias>` via screen, log captured under
     phase_2_verification/results/log_{n}.txt through SSHFS;
     result_{n}.md written with status=RUNNING; PROJECT_STATE §2 registers
     the run so session-start can poll.
  run-experiment  (Finalize mode)
     On sentinel log_{n}.done: read exit code, extract declared metric keys
     from log, update result_{n}.md to COMPLETE or FAILED. No classification.
  experiment-analyst agent  (opus, invoked by Main Agent after Finalize)
     Reads result_{n}.md + spec + IDEA; writes analysis_{n}.md with
     findings in DESIGN_NOTES §9 categories + dominant rollback depth.
  phase2-exit-check  (reads analysis_{n}.md)
     Returns PASS (depth None) or NEEDS-REWORK with a routing-signal table.
     Main Agent routes per depth — not the exit-check:
        depth = None      → proceed to Phase 3
        depth = Low       → Loop 3a (phase2-implementation Case B, module)
        depth = Medium    → Experimental Setup Module or phase1-method-design Case B
        depth = High      → Loop 3b (phase1-method-design Case B, or IDEA reframe)
        depth = Critical  → Phase 0 re-ideation (loop1-ideation-pipeline Case C,
                                                 user-confirmed)
        │ OK (depth None)
        ▼
[Phase 3: Main Experiments]  (phase3-main-experiment skill)
  Architect ↔ Confirmer → framework_v{m}.md  (full matrix: datasets × LLMs ×
                                              baselines + method, per
                                              EXPERIMENT_SETUP.md)
  Coder ↔ Fidelity (per non-carry-forward module; Phase 2 code reused where
                    spec is unchanged)
  run-experiment (Launch + Finalize, once per matrix cell per iteration
                  strategy the Runner declares) → result_{n}.md
  experiment-analyst (per finalized cell) → analysis_{n}.md
  story-coherence-advisor (Context A at Phase 2 exit → Context B at matrix
                           checkpoints) → story_check_{k}.md
  phase3-exit-check (structural + narrative; routing-advisory table)
  Main Agent routes per aggregate depth + story verdict — similar shape to
  Phase 2 routing; None + COHERENT → Phase 4.

[Phase 4: Ablation]  (phase4-ablation skill; runs after Phase 3 PASS)
  ablation-designer → ablation_plan_v{n}.md  (one variant per usable
                                              contribution bullet from
                                              latest story_check)
  Per variant (serial by default):
    Architect ↔ Confirmer → ablation_spec_{handle}_v{r}.md  (minimal
                                                              delta against
                                                              framework_v{m}.md)
    Coder ↔ Fidelity per non-carry-forward module  (most modules carry
                                                     forward from
                                                     phase_3_main_experiment/code/)
    run-experiment (Launch + Finalize, per variant's Cell scope)
    experiment-analyst (per finalized run) → analysis_{n}.md
    story-coherence-advisor (Context C) → story_check_{k}.md  (shared
                                                                directory
                                                                with Phase 3)
  phase4-exit-check (structural completeness + COHERENT-only verdict +
                     per-variant attribution-prediction verdict)
  Main Agent routes per aggregate depth + story verdict — similar shape to
  Phase 3 routing, but per-variant High depth is the ablation's intended
  signal (bullet redirect), not a rollback.
        │
        ▼
[Phase 5: Review]  (phase5-review skill; runs after Phase 4 PASS with COHERENT story_check)
  reviewer-constructive  (parallel by default with adversarial)
     Reads IDEA + framework_v{m}.md + latest story_check_{k}.md +
     PHASE_3_SUMMARY.md + PHASE_4_SUMMARY.md + all analyses + optional
     paper draft. Produces review_constructive_v{n}.md with strengths,
     priority-ordered concerns (severity + routing hint),
     Overall Recommendation.
  reviewer-adversarial
     Same inputs, adversarial framing. Produces
     review_adversarial_v{n}.md with central claim, lead attack,
     objections (severity + routing hint), Summary Verdict.
  phase5-exit-check  (structural completeness + severity aggregation +
                      agreement/disagreement signal + routing advisory)
  Main Agent routes per aggregate severity + agreement signal:
     0 Fatal + ≤2 Major (Writer-only routing)  → Phase 6
     0 Fatal + ≥3 Major (upstream routing)     → Loop 4 — supplementary
     ≥1 Fatal (any routing)                    → Loop 4 — targeted
     ≥1 Fatal with "Unfixable" / IDEA-Refiner routing
                                               → halt, surface to user
                                                 (Phase 0 re-ideation candidate)

[Phase 6: Writing]  (phase6-writing skill; runs after Phase 5 PASS with "Proceed to Phase 6" routing)
  phase6-writing declares section plan (default ML/NLP conference —
    method → experiments → results → related_work → introduction →
    discussion → conclusion → abstract; abstract drafted last).
  writer (per-section, serial in dependency order)
     Reads IDEA + framework_v{m}.md + latest story_check_{k}.md +
     PHASE_3_SUMMARY.md + PHASE_4_SUMMARY.md + PHASE_5_SUMMARY.md +
     both latest reviewer reports + Phase 2/3/4 analyses. Produces
     phase_6_writing/sections/{section}_v{s}.md with drafting rubric
     (Writer-level concerns from reviewers), section draft with inline
     <!-- trace: ... --> (every empirical claim) and
     <!-- addresses: ... --> (per concern) comments, residual notes.
  Paper assembly (Main Agent, Sub-process 3 of phase6-writing)
     Concatenates pinned section files in paper order (abstract →
     introduction → related_work → method → experiments → results →
     discussion → conclusion) into phase_6_writing/drafts/paper_v{n}.md.
  phase6-exit-check (seven binary criteria: paper-draft assembly +
                     per-section structural completeness + claim-
                     evidence trace density + Writer-level concern
                     coverage + contribution-bullet fidelity + spec /
                     summary fidelity + matrix-scope claim calibration)
  Main Agent routes per routing advisory:
     All 7 PASS                              → Phase 5 Case C (paper-draft
                                                review) — the standard
                                                post-draft loop. Phase 5
                                                may close "ready-to-write"
                                                or surface new Writer-
                                                level concerns.
     Criterion 2 / 3 FAIL (structural / trace) → Writer Case B on flagged
                                                  sections (mechanical).
     Criterion 5 / 6 / 7 FAIL (drift /          → Writer Case B on
       overclaim)                                 affected sections; severe
                                                  drift may indicate
                                                  upstream-summary fix or
                                                  Story Advisor revision
                                                  needed first.

  Feedback edge: Phase 6 → Phase 5 Case C → (if Writer-level concerns
  surface) Phase 6 Case B → phase6-exit-check → Phase 5 Case C. Cycle
  terminates when Phase 5 Case C Overall Recommendation is "ready-to-
  write". Submission-prep (bibliography resolution from [Cite: ...]
  handles, trace-stripping, LaTeX conversion) is outside this
  framework's scope.

[Loop 4]  Supplementary experiments / narrative revision
  Triggered by phase5-exit-check routing advisory. Specific routing
  targets:
     Ablation Designer Case B    → phase4-ablation Case B
     Phase 3 Case B rerun        → phase3-main-experiment Case B
     Experimental Setup revisit  → experiment-setup-pipeline then phase3 Case B
     Architect / Phase 1 Case B  → phase1-method-design Case B
     Story Advisor revision      → story-coherence-advisor (Context B or C)
     Refiner round on IDEA       → idea-developer
     Scout / Tester re-invoke    → literature-scout / idea-pressure-tester
  After Loop 4 lands, re-enter phase5-review as Case B.
  Cycle terminates when phase5-exit-check returns PASS with "Proceed
  to Phase 6" routing, or when user-confirmed halt.
```

### The Four Loops

| Loop | Trigger | Action |
|---|---|---|
| **Loop 1** | User intervention during ideation | User and Refiner iterate on idea together with Main Agent |
| **Loop 2** | Tester finds major flaws in idea | Return idea to Refiner for further development |
| **Loop 3** | Experiment results are poor | Diagnose root cause: fix code (3a) or revise idea/design (3b) |
| **Loop 4** | Reviewer raises major issues | Supplement experiments, revise paper |

---

## File Organization

Defined in `file_organization_structure.md`. Key structure:

```
project_root/
├── PROJECT_STATE.md          # session state — read at start, update at end
├── CLAUDE.md                 # hard rules for Main Agent
├── _logs/                    # persistent cross-session logs
├── phase_0_ideation/
├── phase_1_design/
├── phase_2_verification/
├── phase_3_main_experiment/
├── phase_4_ablation/
├── phase_5_review/
└── phase_6_writing/
```

Agent descriptions live in `agents/`. Custom skills live in `skills/`.
Reference implementation for inspiration: `Auto-claude-code-research-in-sleep-main/`.

---

## Current Status

- Phase 0 framework complete: Loop 1 (ideation), Loop 2 (stress test), Experimental Setup Module — all built under `.claude/skills/` and `.claude/agents/`.
- Phase 1 (Method Design) framework complete: `method-architect` + `spec-confirmer` agents, `phase1-method-design` pipeline, `phase1-exit-check` rubric — per DESIGN_NOTES §6. Not yet exercised against a real idea.
- Phase 2 framework complete end-to-end: Code Implementation sub-phase (`code-implementer` + `code-fidelity-checker` + `phase2-implementation`, per DESIGN_NOTES §7), Execution sub-phase (`run-experiment` skill — Launch / Finalize modes, SSHFS + background launch, per DESIGN_NOTES §8), Analysis sub-phase (`experiment-analyst` opus agent, per DESIGN_NOTES §9), and Exit gate (`phase2-exit-check` — surfaces dominant rollback depth as a routing signal; Main Agent owns the Loop 3a / Medium-revisit / Loop 3b / Phase 0 routing). Upstream retrofitted: `method-architect` and `spec-confirmer` now require a Runner / Driver module as the last module, whose Dependencies name the minimum-viable slice (1 dataset × 1 LLM × method + 1–2 baselines), whose Outputs name the logged metric keys verbatim, and whose Operation states the call order. `code-implementer` documents the invocation command in the Runner's README. Not yet exercised end-to-end against a real idea.
- Phase 3 (Main Experiments) framework complete: `phase3-main-experiment` orchestration skill (spec upgrade via Architect ↔ Confirmer → code upgrade via Coder ↔ Fidelity with carry-forward classification → matrix execution via multiple `run-experiment` calls → per-cell Analyst → Story Advisor checkpoints), `phase3-exit-check` rubric (structural matrix completeness + narrative-verdict criterion + aggregate-depth routing advisory), and a full rewrite of `story-coherence-advisor` as an opus agent under `.claude/agents/` (three invocation contexts: A/Phase-2-exit, B/Phase-3-checkpoint, C/Phase-4-ablation-integration; produces `story_check_{k}.md` with narrative arc, per-link alignment, fracture diagnosis with method-ahead-of-story vs. story-ahead-of-method direction, falsifiable contribution bullets, binary verdict). Not yet exercised against a real idea. Matrix iteration strategy (single-process vs. per-cell vs. hybrid) is declared by the Architect in the Runner's §Operation; the skill does not choose.
- Phase 4 (Ablation) framework complete: full rewrite of `ablation-designer` as an opus agent under `.claude/agents/` (two invocation cases A/B; reads latest `story_check_{k}.md` as the primary attribution anchor and produces `ablation_plan_v{n}.md` with one variant per usable contribution bullet — each variant names component, operation, falsifiable expected outcome vs. named baseline, entanglement, cell scope, priority), `phase4-ablation` orchestration skill (four sub-processes inheriting the Phase 3 shape: plan design → per-variant spec delta via Architect ↔ Confirmer → per-variant code upgrade via Coder ↔ Fidelity with carry-forward from Phase 3 → per-variant run-experiment + Analyst + Story Advisor Context C; variants processed serially by default), and `phase4-exit-check` rubric (six binary criteria including per-variant attribution-prediction verdict and COHERENT-only story verdict — no carve-out, Phase 4 is the attribution-resolution point). Key rule: per-variant High rollback depth is the ablation's intended signal (bullet redirect), NOT a Main-Agent rollback call — Critical depth IS a rollback (Phase 3 Main Results contradicted). Not yet exercised against a real idea. Old thin `agents/ablation-designer.md` and `agents/story-coherence-advisor.md` at project root are superseded and pending deletion.
- Phase 5 (Review) framework complete: full rewrite of `reviewer-constructive` and `reviewer-adversarial` as opus agents under `.claude/agents/` (each with three invocation contexts A/B/C — fresh, post-Loop-4 re-review, paper-draft review; both read IDEA + `framework_v{m}.md` + latest `story_check_{k}.md` + `PHASE_3_SUMMARY.md` + `PHASE_4_SUMMARY.md` + all analyses + optional paper draft from `phase_6_writing/`; concerns / objections each carry severity Fatal/Major/Minor + one routing hint from a normalized list; Constructive gives fixable gaps + Overall Recommendation, Adversarial gives attack angles + Summary Verdict with no fix suggestions), `phase5-review` orchestration skill (two sub-processes: paired reviewer invocation with parallel-by-default / serial-on-request, then structural sanity + user surfacing of Agreements / Disagreements computed by Routing hint + Evidence citation match, then handoff to `phase5-exit-check`), and `phase5-exit-check` rubric (six binary criteria including paired-report existence, structural completeness per agent's Output Format, every concern/objection has severity + routing hint, internal consistency between severity distribution and stated verdict, agreement/disagreement signal structurally computed, evidence citations traceable). Key design decisions: (i) Phase 5 PRECEDES Phase 6 on the build order — review-drives-writing, don't invest in prose around a story a reviewer would reject; (ii) paper draft is OPTIONAL (Case C) — reviewers operate on research artifacts by default; (iii) reviewers run in parallel by default — distinct framings, no cross-dependency; (iv) exit-check surfaces Loop 4 signal but does not decide Loop 4 — Main Agent routes with user consultation. Not yet exercised against a real idea. Old thin `agents/reviewer-constructive.md` and `agents/reviewer-adversarial.md` at project root are superseded and pending deletion (same pattern as the ablation-designer + story-coherence-advisor old drafts).
- Phase 6 (Writing) framework complete: full rewrite of the `writer` as an opus agent under `.claude/agents/` (per-section invocation — one section per call in the declared drafting order; reads IDEA + `framework_v{m}.md` + latest `story_check_{k}.md` + `PHASE_3_SUMMARY.md` + `PHASE_4_SUMMARY.md` + `PHASE_5_SUMMARY.md` + both latest reviewer reports + Phase 2/3/4 analyses; produces `phase_6_writing/sections/{section}_v{s}.md` with drafting rubric, section draft with inline `<!-- trace: ... -->` on every empirical claim and `<!-- addresses: ... -->` per Writer-level concern, residual notes, revision notes; two invocation cases A/B), `phase6-writing` orchestration skill (three sub-processes — section plan declaration with paper-type conventions, per-section Writer invocation serial in dependency order with abstract-last invariant, paper assembly by concatenating pinned section files into `phase_6_writing/drafts/paper_v{n}.md`), and `phase6-exit-check` rubric (seven binary criteria: paper-draft assembly + per-section structural completeness + claim-evidence trace density + Writer-level concern coverage + contribution-bullet fidelity + spec / summary fidelity + matrix-scope claim calibration). Key design decisions: (i) per-section drafting (not whole-paper) — smaller context per invocation, versioned independently, clean Case B revision; (ii) serial drafting with abstract-last — abstract summarizes the full paper, which requires all other sections; parallel drafting would produce cross-section inconsistency; (iii) Writer-level concerns from reviewers are the *drafting rubric*, not just guidance — unaddressed-and-not-declined concerns fail exit-check Criterion 4; (iv) inline traces on every empirical claim allow the exit-check to audit claim-evidence fidelity structurally without re-interpreting prose; (v) Phase 6 feedback edge to Phase 5 Case C closes the review-writing loop — the draft is written, then Phase 5 re-invokes Case C against it, Writer-level concerns drive Case B revision, cycle terminates on Phase 5 "ready-to-write". Not yet exercised against a real idea.
- Framework design: all Phase 0–6 modules built. Framework is end-to-end complete; no active research project has exercised it yet.

---

## Key Terminology Notes

- "frameworker" in early notes = **Architect** (`method-architect`)
- "tester" = **Tester** (`idea-pressure-tester`)
- "story module" = **Story Advisor** (`story-coherence-advisor`)
- Loop numbering (1–4) matches the description above
