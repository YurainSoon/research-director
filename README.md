# Auto-Research: A Multi-Agent Framework for End-to-End Academic Research

*[English](README.md) · [中文](README_CN.md)*

A Claude-Code-native framework for the full lifecycle of academic research — from raw idea to submitted paper — orchestrated by **14 specialized agents** across **23 skills**. The human researcher acts as a high-level director; a Main Agent orchestrates all other specialized agents and drives continuous progress.

---

## What this is

A six-phase research pipeline with four feedback loops. Each phase produces artifacts the next phase consumes; each loop routes work back on failure. The Main Agent only monitors the inner agent-to-agent loops — it does not inject its own judgment mid-loop.

- **Phase 0** — Ideation (Loop 1 refinement, Loop 2 stress test, Experimental Setup audit)
- **Phase 1** — Method Design (Architect ↔ Confirmer)
- **Phase 2** — Small-Scale Verification (Coder ↔ Fidelity Checker → run-experiment → Analyst)
- **Phase 3** — Main Experiments (full matrix: datasets × LLMs × baselines)
- **Phase 4** — Ablation (per-variant attribution against contribution bullets)
- **Phase 5** — Review (Constructive Reviewer + Adversarial Reviewer, paired)
- **Phase 6** — Writing (per-section drafting with claim-evidence trace)

Between phases, exit-check skills gate transitions. The Story Coherence Advisor runs continuously from Phase 2 onward, auditing whether the evolving evidence still supports the story the paper plans to tell.

---

## Pipeline overview

```
User provides raw idea
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 0: Ideation                           │
│   Scout → Refiner → Loop 1 exit             │
│   Tester → Loop 2 exit (retreat on fail)    │
│   Experiment Setup Auditor                  │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 1: Method Design                      │
│   Architect ↔ Confirmer  (max 3 rounds)     │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 2: Small-Scale Verification           │
│   Coder ↔ Fidelity Checker (per module)     │
│   run-experiment (Launch → Finalize)        │
│   Analyst → rollback-depth signal           │
│     Loop 3a: code fix                       │
│     Loop 3b: spec / idea rollback           │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 3: Main Experiments (full matrix)     │
│   Story Advisor checkpoints                 │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 4: Ablation                           │
│   Ablation Designer → per-variant runs      │
│   Story Advisor Context C                   │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 5: Review                             │
│   Constructive + Adversarial (paired)       │
│     Loop 4: supplementary evidence          │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 6: Writing                            │
│   Writer (per section, serial)              │
│   → Phase 5 Case C (paper-draft review)     │
└─────────────────────────────────────────────┘
```

**The four loops.** *Loop 1* is Scout ↔ Refiner idea refinement (Phase 0). *Loop 2* is adversarial stress-testing, with retreat-on-fail back to Loop 1 (Phase 0). *Loop 3a* and *Loop 3b* are Phase 2 recovery: 3a re-implements a specific module after an Analyst code-bug diagnosis; 3b retreats to the spec — or further, to the idea — when the failure is deeper. *Loop 4* is Phase 5 supplementary evidence: a reviewer found a Fatal/Major gap and the Main Agent routes back to Phase 3 or Phase 4 to collect missing evidence.

See [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) for the full pipeline and the four loops in detail.

---

## Agents (.claude/agents/)

| Agent | Role |
|---|---|
| `idea-developer` | Refines raw ideas into precise, scoped proposals (Loop 1 / Loop 2 retreat). |
| `idea-pressure-tester` | Adversarial stress tester — four dimensions, independent counter-search. |
| `literature-scout` | Systematic literature search: novelty assessment, counter-evidence, baseline audit. |
| `experiment-setup-auditor` | Aggregates verified datasets / baselines / LLMs / reusable code into `EXPERIMENT_SETUP.md`. |
| `method-architect` | Translates the idea into a module-decomposed implementation spec. |
| `spec-confirmer` | Pre-implementation spec validator — completeness / ambiguity / dual-anchor alignment. |
| `code-implementer` | Implements one module at a time from the confirmed spec. |
| `code-fidelity-checker` | Post-implementation static auditor — code vs. spec. |
| `experiment-analyst` | Reads `result_{n}.md` + produces `analysis_{n}.md` with DESIGN §9 diagnosis categories. |
| `story-coherence-advisor` | Narrative coherence auditor — COHERENT / FRACTURED verdict, falsifiable contribution bullets. |
| `ablation-designer` | One variant per usable contribution bullet; falsifiable predictions. |
| `reviewer-constructive` | Fixable-gap pre-submission reviewer; routing hints for each concern. |
| `reviewer-adversarial` | Hostile reviewer; lead attack identification; no fix suggestions. |
| `writer` | Per-section paper drafter with inline claim-evidence traces and Writer-level concern coverage. |

## Skills (.claude/skills/)

23 orchestration skills, grouped:

- **Session management:** `session-start`, `session-end`
- **Loop 1 / Loop 2:** `loop1-ideation-pipeline`, `loop1-exit-check`, `loop2-stress-test`, `loop2-exit-check`
- **Experimental Setup:** `experiment-setup-pipeline`, `experiment-setup-exit-check`
- **Phase 1 / 2:** `phase1-method-design`, `phase1-exit-check`, `phase2-implementation`, `phase2-exit-check`, `run-experiment`
- **Phase 3 / 4:** `phase3-main-experiment`, `phase3-exit-check`, `phase4-ablation`, `phase4-exit-check`
- **Phase 5 / 6:** `phase5-review`, `phase5-exit-check`, `phase6-writing`, `phase6-exit-check`
- **Meta:** `create-agent`, `skill-creator`

---

## File organization

See [`file_organization_structure.md`](file_organization_structure.md). Short version:

```
project_root/
├── .claude/
│   ├── agents/              # 14 agent definitions
│   └── skills/              # 23 orchestration skills
├── PROJECT_STATE.md         # living session state — overwritten each session-end
├── PROJECT_OVERVIEW.md      # canonical pipeline + loop documentation
├── file_organization_structure.md
├── phase_0_ideation/        # created on first use
├── phase_1_design/
├── phase_2_verification/
├── phase_3_main_experiment/
├── phase_4_ablation/
├── phase_5_review/
└── phase_6_writing/
```

---

## Quick start

1. Install [Claude Code](https://docs.claude.com/en/docs/claude-code) if you haven't already.
2. Clone this repo and `cd` into it.
3. Configure your execution environment. `run-experiment` expects a setup that can (a) execute the Runner's invocation command, (b) capture stdout+stderr to `phase_2_verification/results/log_{n}.txt`, (c) write a sentinel `log_{n}.done` on exit, (d) run detached so the launch survives session termination. Local Python, remote SSH (with or without SSHFS), SLURM, and Docker are all supported. Copy [`CLAUDE.md.example`](CLAUDE.md.example) to `CLAUDE.md`, pick the backend block that matches your setup, and fill in the placeholders.
4. Open the project in Claude Code and type `start session`. The `session-start` skill will restore state from `PROJECT_STATE.md`.
5. Provide your research idea as a starting point and let the Main Agent drive Loop 1.

For a detailed walkthrough of what each phase expects, read [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md).

---

## Status

Structurally complete — Phase 0–6 modules all built under `.claude/skills/` and `.claude/agents/` — but not yet exercised end-to-end against a real research idea. See TODO #3.

---

## TODO

1. **Composability refactor.** The pipeline is tightly coupled; running just a sub-chain (e.g., `idea-pressure-tester` → `story-coherence-advisor` → `reviewer-adversarial`) currently requires the full upstream artifact tree. The direction is to evolve each agent and skill toward (a) abstract input contracts with path injection via the invocation brief, (b) minimal-input degraded modes when upstream artifacts are absent, and (c) pre-composed short-chain skills such as a hypothetical `lite-review`.

2. **Execution backend abstraction.** `run-experiment` defines a four-point execution contract but does not yet provide a configuration layer for selecting a backend. A future `execution.yaml` + `execution_backends/` layer should let users declare their backend (local / remote SSH / SLURM / container) once and have every skill pick it up without ad-hoc wiring.

3. **End-to-end demo.** The framework has been designed and built but never exercised end-to-end against a real research idea. A reference run on a small, tractable idea is needed to validate the pipeline in practice and to give external readers a concrete example. *This is the highest-priority gap for external adoption.*

4. **Paper figure generation.** The framework does not yet generate paper figures — main-result plots, architecture diagrams, qualitative examples, etc. The Writer produces text with inline claim-evidence traces only; figures remain a manual step after Phase 6.

5. **Cross-platform adapter layer** *(optional, lower priority)*. Current agent and skill definitions are Claude-Code-native. Porting to Codex, openclaw, or other agent harnesses would need an explicit adapter for agent frontmatter, skill schema, and tool primitives.

---

## License

MIT — see [`LICENSE`](LICENSE).

---

## Acknowledgements

This framework was inspired by the broader wave of agent-driven research tooling built on top of Claude Code's skill and agent systems. Claude Code and its agent/skill model are developed by [Anthropic](https://docs.claude.com/en/docs/claude-code).
